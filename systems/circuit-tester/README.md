# Circuit Tester (QC2)

[← Back to overview](../../README.md)

**In one sentence:** an automated bench that tests the bare pacemaker circuit before it is sealed into its case: it powers the board from a programmable battery simulator, runs up to 13 electrical tests, and measures the circuit's current draw after every one.

![Circuit tester bench](../../images/benches/circuit-test-bench.jpg)
*Two stations. Each has a pogo‑pin jig with a toggle clamp (left and right), an oscilloscope, a function generator, a programming wand, a power profiler and the shared tester board.*

| | |
|---|---|
| **Status** | In daily production use, 2 stations |
| **Devices** | Circuits for single chamber and single chamber rate‑responsive pacemakers, and for dual chamber MVP pacemakers |
| **Built with** | Python · PyVISA · pySerial · PyUSB · Nordic PPK2 API · threading · openpyxl · shared Arduino firmware · compiled to one `.exe` with Nuitka |
| **Size** | ~8,300 lines of Python (shares the firmware and device link with the [Pacemaker Tester](../pacemaker-tester/)) |
| **In production** | 400+ circuits tested |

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
| Urgent mode test | The "urgent" safety mode a doctor can trigger must deliver the right pulse |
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
  PC["Bench PC<br/>Circuit Tester .exe"]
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
  PPK -->|"normal … end‑of‑life voltage<br/>current in µA"| CKT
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
  S["Start: station + tests<br/>e.g. all · or p i b · or s 2.0 bi"] --> I["Power the circuit from the power profiler<br/>Read it through the wand"]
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
| Launcher | `main.py` → **`Circuit Tester.exe`** | GUI launcher v1.0: test buttons per model, sensitivity selection, launches either station with live output. Each launch starts the same `.exe` again in tester mode, which decodes the test sequence and runs it |
| | `START-PM-TESTER.bat` + `start_pm.ps1` | Console that lists every test key and the sensitivity sub‑options, for running from source on the development PC |
| Test sequences | `TESTER_CKT_SC.py` → `.enc` | Single‑chamber circuits: 12 tests in a table |
| | `TESTER_CKT_DR_MVP.py` → `.enc` | Dual‑chamber circuits: 13 tests in a table, A and V channels |
| Power & current | `Current_measurement_PPK2.py` | Power profiler as a programmable battery and µA meter; a lock file stops two stations from grabbing it at the same time during start‑up |
| Device link | `serial_SMARTE_DR_wrapper.py`, `serial_crc_wrapper.py` | Same wand protocol as QC1, with extra telemetry‑error recovery |
| Instruments | `pyvisa_OSC_wrapper.py`, `pyvisa_FG_wrapper.py`, `pyvisa_ARDUINO_wrapper.py`, `pyvisa_PSU_wrapper.py` | Scope, function generator, tester board, optional bench supply |
| Shared data | `Buffer_IO.py` | Device settings, code tables, current limits, Excel row map |
| Reporting | `XLS_WRAPPER_SC_CKT.py`, `XLS_WRAPPER_DR_MVP_CKT.py` | The circuit QC form: a section per test with its own PASS/FAIL and time stamp |
| Configuration | `config_t1.txt` / `config_t2.txt` | Ports, scope address, function generator serial and power profiler port per station |
| Build & release | `Encrypt.py` + `build.bat` | Encodes both test sequences into `.enc` files and compiles `main.py`, with the power‑profiler, instrument, device and report modules, into one `Circuit Tester.exe` (Nuitka). Then it collects the release folder ([how releases work](../../README.md#how-the-software-reaches-the-shop-floor)) |

### Engineering choices worth noting

- **Choose exactly what to re‑test.** `s 2.0 bi 3.0 uni` runs only those sensitivity values and configurations; `p i b` runs pulse width, impedance and battery.
- **Parallel measurement.** In the high‑energy test, a background thread records current for 60 seconds while the main thread measures rate, amplitude and pulse width.
- **Current limits that follow the device.** In rate response, the allowed current is chosen from the rate the circuit actually reached.
- **Clean power switching.** Sensitivity and noise tests switch the circuit to its own battery input and turn the simulator off, so supply noise cannot fake a heartbeat.
- **Source stays on the development PC.** The bench runs a compiled `.exe` and encoded test sequences. Each station runs as its own process, so stopping one never touches the other.

---

## Deployment

1. Place the circuit on the pogo‑pin jig and close the clamp.
2. In **Circuit Tester.exe**, choose the model and tests and press *Launch T1* or *Launch T2*. On the development PC the same run can be started from source, e.g. `TESTER_CKT_DR_MVP.py t1 all`.
3. Each test prints its values, current draw and PASS/FAIL; the end shows "ALL TESTS PASSED" or the failed test names.

**Output:** one Excel file per day, per model, per station (`DD-MM-YYYY_MODEL_T1.xlsx` or `_T2`), one column per circuit, with a PASS/FAIL row and a time stamp for every test section.

**Choosing sensitivity levels.** In the GUI launcher (v1.0) the operator picks the tests for each model and launches either station. Clicking *Sensitivity* opens a panel. The operator ticks which sensing levels to run and in which lead configuration (bipolar, unipolar), or presses *Full Sensitivity* to run them all. A re‑test can then cover only the levels that failed. Click a picture to see the full window.

<table>
<tr>
<td width="50%"><a href="../../images/gui/circuit-tester-single-chamber-sensitivity-panel.png"><img src="../../images/gui/circuit-tester-sensitivity-single-crop.png" alt="Sensitivity panel, single chamber"></a></td>
<td width="50%"><a href="../../images/gui/circuit-tester-dual-chamber-sensitivity-panel.png"><img src="../../images/gui/circuit-tester-sensitivity-dual-crop.png" alt="Sensitivity panel, dual chamber"></a></td>
</tr>
<tr>
<td>Single chamber and single chamber rate‑responsive pacemakers: three sensing levels, each bipolar and unipolar</td>
<td>Dual chamber MVP pacemaker: three atrial and three ventricular levels, each bipolar and unipolar</td>
</tr>
</table>

### What the operator sees during a test

The pictures below are the real GUI filled with **placeholder data**: the serial numbers are `SN-03` to `SN-05`, the readings use the same made‑up set values as the [sample reports](../../sample-reports/), and battery voltages are shown as "hidden".

**While testing**

![Circuit tester GUI: T1 running all tests, T2 finished a sensitivity re-test, placeholder data](../../images/gui/circuit-tester-gui-live.png)
*T1 is running all tests on a single chamber circuit and has reached the sensitivity test. On T2 the operator pressed* Sensitivity *on the dual chamber card and chose only two levels: atrial 0.8 bipolar and ventricular 3.0 unipolar. The command is therefore `dc t2 s 0.8 bi 3.0 uni`, and only those two levels are measured.*

**When the runs are finished**

![Circuit tester GUI after the runs: T1 all tests passed, T2 stopped at an impedance failure, placeholder data](../../images/gui/circuit-tester-gui-results.png)
*T1 passes every section and ends with **ALL TESTS PASSED**. On T2 one impedance reading (ventricle, unipolar, 1200 Ω test load) comes back as 1795, so the impedance section ends in **FAIL**. The run stops there and lists "FAILED TEST(S) ‑ IMPEDANCE TEST" with the model and serial number.*

**How to read a pane**
- Each test section prints its measured values, then the current the circuit draws, its own PASS or FAIL, and the time it finished. The same values and times go into the Excel file.
- The run stops at the first section that fails, so a faulty circuit is flagged straight away.
- Green lines are passes. When a reading fails, only its value turns red (for example 1795 on a 1200 Ω load), so the operator sees straight away which reading failed. The section's FAIL and the FAILED TEST(S) line are red too. The last lines repeat the model and serial number, so the verdict can't be confused with the next circuit.
- "✓ Test completed successfully" only means the run finished. The circuit's result is the ALL TESTS PASSED or FAILED TEST(S) line above it.

### Failures and re‑tests

![Circuit tester GUI showing two failures and how each is repeated, placeholder data](../../images/gui/circuit-tester-gui-retest.png)
*Two re‑tests that cover only what failed. On T1 a single chamber circuit (SN‑06) passes amplitude, pulse width and impedance. At sensitivity, the 4.0 bipolar level reads "Out of range ‑ Low Sensitivity ‑ 2.6", so the run stops with FAILED TEST(S) ‑ SENSITIVITY TEST. The operator opens the Sensitivity panel, ticks only 4.0 bipolar and launches again (`sc t1 s 4.0 bi`), and that one level now passes. On T2 the dual chamber circuit from the run above (SN‑04) failed impedance. The operator selects only* Impedance *and relaunches (`dc t2 i`), and all 20 impedance readings pass.*

**How a test is repeated**
1. Read the red value and the FAILED TEST(S) line to see what failed.
2. Check the circuit's seating on the pogo pins if needed.
3. Select only the failed test, or only the failed sensitivity levels in the panel, and launch the same station again.
4. A run of selected tests writes into the same column of that day's Excel form, so the circuit keeps one column. A full All Tests run starts a new column.

### Release to the production PC

The production PC never holds the source. Its folder contains only:

| File | What it is |
|---|---|
| `Circuit Tester.exe` | The GUI and all drivers, compiled |
| `TESTER_CKT_SC.enc` | Single‑chamber circuit test sequence, encoded |
| `TESTER_CKT_DR_MVP.enc` | Dual‑chamber circuit test sequence, encoded |
| `config_t1.txt`, `config_t2.txt` | Each station's ports, instruments and power profiler |
| `QC2 Test Logs TESTER 1/`, `QC2 Test Logs TESTER 2/` | The daily Excel files, kept between releases |

**Updating it:** change and test the code on the development PC → run `build.bat` → copy the new `.exe` and `.enc` files over the old ones. See [how releases work](../../README.md#how-the-software-reaches-the-shop-floor).

### Sample report

![First three test sections of a circuit form, placeholder data](../../images/reports/qc2-single-chamber-rr-circuit-t2-top.png)
*A circuit form in the real production layout, filled with placeholder data: first 3 of 12 sections. Two circuits fail sensitivity and carry on. The last circuit has no emergency‑pacing output, so the safety stop ends its run. The real form prints a tolerance next to every set value for the operator; the sample shows "hidden" instead.*

**[See the full sample forms for every pacemaker type →](../../sample-reports/#circuit-tester-qc2-one-form-per-pacemaker-type)**
