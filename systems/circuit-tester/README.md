# Circuit Tester (QC2)

[← Back to overview](../../README.md)

**In one sentence:** an automated bench that tests the bare pacemaker circuit before it is sealed into its case: it powers the board from a programmable battery simulator, runs up to 13 electrical tests, and measures the circuit's current draw after every one.

![Circuit tester bench](../../images/benches/circuit-test-bench.jpg)
*Two stations. Each has a pogo‑pin jig with a toggle clamp (left and right), an oscilloscope, a function generator, a programming wand, a power profiler and the shared tester board.*

| | |
|---|---|
| **Status** | In daily production use, 2 stations |
| **Devices** | Single‑chamber circuits (8820, 297) and dual‑chamber circuits (747R MVP) |
| **Built with** | Python · PyVISA · pySerial · PyUSB · Nordic PPK2 API · threading · openpyxl · shared Arduino firmware |
| **Size** | ~8,300 lines of Python (shares the firmware and device link with the [Pacemaker Tester](../pacemaker-tester/)) |
| **In production** | 584 full test runs, 9 March – 13 April 2026 |

---

## Why it was needed

A fault found after the circuit is welded inside its case wastes the battery, the case and hours of assembly. Testing the bare circuit first catches problems while they are cheap to fix. Measuring **current draw** matters because a pacemaker must run for years on one battery: a circuit that draws a little too much is a fault, even if every pulse looks correct.

## What it tests

| Check | What it means in plain words |
|---|---|
| Amplitude & leakage | Pulse strength at three settings, in both lead configurations, on each channel; no leakage onto the wrong output |
| Pulse width | Three pulse lengths, both configurations, each channel |
| Lead impedance | Real resistor loads switched in by relays (three values plus open circuit and short circuit); the device must measure each correctly |
| Sensitivity | Three sensing levels per channel; the operator can choose which values and configurations to run |
| Emergency pacing | The "urgent" safety mode a doctor can trigger must deliver the right pulse |
| Rate | Rate check at low energy, with impedance and low‑energy current |
| Battery states | The power profiler lowers the supply voltage to beginning‑, elective‑replacement‑ and end‑of‑life levels; the device must report each state and switch mode |
| Noise | Interference at two frequencies, each channel, both configurations |
| High energy | Maximum amplitude and pulse width at a fast rate, with a 60‑second current measurement running in parallel |
| Pulse shape | Leading and trailing edge, average and slew, both configurations |
| AV delay | Three pacing delays, a sensing delay and fast‑heartbeat tracking (dual chamber) |
| Magnet | Magnet mode, magnet rate at each battery state, rate and amplitude before and after |
| Rate response | The jig shakes the circuit; the rate must rise, and the allowed current rises with the achieved rate |

---

## How it works

```mermaid
flowchart LR
  PC["Bench PC<br/>Python test scripts"]
  subgraph ST["One test station (two per bench)"]
    PPK["Power profiler<br/>battery simulator + current meter"]
    WAND["Programming wand"]
    OSC["Oscilloscope"]
    FG["Function generator"]
    BOARD["Tester board rev 2.1"]
    JIG["Pogo‑pin jig"]
    CKT(("Bare circuit"))
  end
  PC --> PPK
  PPK -->|"2.85 V … end‑of‑life voltage<br/>current in µA"| CKT
  PC --> WAND
  WAND -->|"telemetry"| CKT
  PC --> OSC
  PC --> FG
  FG --> BOARD
  PC --> BOARD
  BOARD -->|"loads, polarity, routing"| JIG
  JIG --- CKT
  CKT -->|"pulses"| OSC
  PC --> XL[("Excel QC record")]
```

### A table-driven test runner with a safety stop

```mermaid
flowchart TD
  S["Start: station + tests<br/>e.g. all · or p i b · or s 1.5 bi"] --> I["Power the circuit at 2.85 V<br/>Read it through the wand"]
  I --> L{"Next test in the table?"}
  L -->|"yes"| T["Run the test"]
  T --> C["Measure current draw"]
  C --> D{"Result"}
  D -->|"PASS"| L
  D -->|"FAIL"| N["Mark FAIL · continue"]
  N --> L
  D -->|"current out of range<br/>or no correct output"| STOP["Stop all remaining tests<br/>to protect the circuit"]
  L -->|"no more"| E["Write every test's result to Excel<br/>+ backup copy"]
  STOP --> E
```

Every test returns one of three answers: **pass**, **fail but safe to continue**, or **stop now**. A circuit that draws abnormal current may have a short, so the runner stops rather than keep stressing it.

---

## Code structure

| Layer | Module | Job |
|---|---|---|
| Launcher | `START-PM-TESTER.bat` + `start_pm.ps1` · GUI launcher v1.0 | Lists every test key and the sensitivity sub‑options; GUI launches either station |
| Test sequences | `TESTER_CKT_PINNR.py` | Single‑chamber circuits: 12 tests in a table |
| | `TESTER_CKT_DR_MVP.py` | Dual‑chamber circuits: 13 tests in a table, A and V channels |
| Power & current | `Current_measurement_PPK2.py` | Power profiler as a programmable battery and µA meter; a lock file stops two stations from grabbing it at the same time during start‑up |
| Device link | `serial_SMARTE_DR_wrapper.py`, `serial_crc_wrapper.py` | Same wand protocol as QC1, with extra telemetry‑error recovery |
| Instruments | `pyvisa_OSC_DR_PINNR_wrapper.py`, `pyvisa_FG_wrapper.py`, `pyvisa_ARDUINO_wrapper.py`, `pyvisa_PSU_wrapper.py` | Scope, function generator, tester board, optional bench supply |
| Shared data | `Buffer_IO.py` | Device settings, code tables, current limits, Excel row map |
| Reporting | `XLS_WRAPPER_PINNR_CKT.py`, `XLS_WRAPPER_DR_MVP_CKT.py` | The circuit QC form: a section per test with its own PASS/FAIL and time stamp |
| Configuration | `config_t1.txt` / `config_t2.txt` | Ports, scope address, function generator serial and power profiler port per station |

### Engineering choices worth noting

- **Choose exactly what to re‑test.** `s 1.5 bi 2.5 uni` runs only those sensitivity values and configurations; `p i b` runs pulse width, impedance and battery.
- **Parallel measurement.** In the high‑energy test, a background thread records current for 60 seconds while the main thread measures rate, amplitude and pulse width.
- **Current limits that follow the device.** In rate response, the allowed current is chosen from the rate the circuit actually reached.
- **Clean power switching.** Sensitivity and noise tests switch the circuit to its own battery input and turn the simulator off, so supply noise cannot fake a heartbeat.

---

## Deployment

1. Place the circuit on the pogo‑pin jig and close the clamp.
2. Run, e.g. `TESTER_CKT_DR_MVP.py t1 all`, or press *Launch T1* in the GUI.
3. Each test prints its values, current draw and PASS/FAIL; the end shows "ALL TESTS PASSED" or the failed test names.

**Output:** one Excel file per day, per model, per station (e.g. `01-04-2026_297_T1.xlsx`), one column per circuit, with a PASS/FAIL row and a time stamp for every test section.

![Circuit tester GUI](../../images/gui/circuit-tester-gui.png)
*GUI launcher v1.0: tests per model (the sensitivity button opens value selection), two live output panes.*

### Sample report (from the anonymised template)

| Section | Example rows | Result |
|---|---|---|
| Test 1 · Amplitude & leakage | 3 amplitudes × 2 configurations × A and V, leakage, current | PASS |
| Test 2 · Sensitivity | 3 levels × 2 configurations × A and V, current | PASS |
| Test 3 · Emergency pacing | Amplitude A/V, rate, pulse width A/V, current | PASS |
| Test 4 · Rate | Rate, low‑energy impedance A/V, low‑energy current | PASS |
| … up to Test 13 · AV delay | 3 pacing delays, sensing delay, tracking, current | PASS |
