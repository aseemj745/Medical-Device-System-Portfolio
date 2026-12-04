# Pacemaker Tester (QC1)

[← Back to overview](../../README.md)

**In one sentence:** an automated test bench that checks every finished pacemaker at four production stages: it programs the device wirelessly, measures every pulse with an oscilloscope, and writes a PASS/FAIL record to Excel.

![Pacemaker auto-test bench](../../images/benches/pacemaker-test-bench.jpg)
*Test Bench 3: two stations (Tester‑1 and Tester‑2) share one PC. Each station has an oscilloscope, a function generator, a programming wand, a tester board and a motorised jig.*

| | |
|---|---|
| **Status** | In daily production use, 2 stations |
| **Devices** | Single chamber: Pinnacle 8820, Pinnacle‑R 297 (rate responsive) · Dual chamber: Charak 747R, standard and MVP modes |
| **Stages** | 4 per device: after electronics assembly, after welding + leak test, after epoxy (before burn‑in), after burn‑in |
| **Built with** | Python · PyVISA · pySerial · PyUSB · openpyxl · Arduino Mega firmware · custom tester PCB |
| **Size** | ~7,500 lines of Python + ~240 lines of firmware |

---

## Why it was needed

Each pacemaker passes through this test **four times**. By hand, an operator programs the device with a programmer, reads amplitude, rate and pulse width from the oscilloscope screen, moves a magnet by hand, and writes everything on a paper form. It is slow, varies between operators, and a single misread value is easy to miss.

## What it tests

| Check | What it means in plain words | Single | Dual |
|---|---|:---:|:---:|
| Shipping‑mode check | The device must arrive with pacing switched off; a device that has reset itself is caught | ✓ | ✓ |
| Battery | The battery voltage the device reports must be in range (one variant sets the limits by serial range, for a newer 3.1 V battery type) | ✓ | ✓ |
| Amplitude & leakage | Pulse strength in both lead configurations, and no pulse may leak onto the wrong output | ✓ | ✓ |
| Sensitivity | The function generator plays simulated heartbeats of rising size; the test finds the smallest one the pacemaker notices | ✓ | ✓ |
| Rate | Pulses per minute | ✓ | ✓ |
| Pulse width | Length of each pulse | ✓ | ✓ |
| Lead impedance | The device's own impedance reading on a known load | ✓ | ✓ |
| Magnet response | A stepper motor moves a real magnet over the device: magnet rate, magnet amplitude, and pacing continues over heartbeats | ✓ | ✓ |
| Noise response | Interference at two frequencies; the device must react the right way to each | ✓ | ✓ |
| Pulse shape | Leading and trailing edge voltage, average, slew; plus a high‑amplitude pulse | ✓ | ✓ |
| Rate response | The jig shakes the device for 30 seconds; the rate must rise | rate‑responsive model | ✓ |
| AV delay | Time between the atrial and ventricular pulse when pacing, when sensing, and when following fast heartbeats | | ✓ |
| Back to shipping mode | Battery re‑checked, device reprogrammed to shipping mode, confirmed | ✓ | ✓ |

The amplitude test acts as a **gate**: if a device cannot produce correct pulses, the remaining tests are skipped and it fails immediately.

---

## How it works

```mermaid
flowchart LR
  PC["Bench PC<br/>Python test scripts"]
  subgraph ST["One test station (two per bench: T1, T2)"]
    WAND["Programming wand<br/>serial link + CRC‑16"]
    OSC["Oscilloscope<br/>USB · SCPI commands"]
    FG["Function generator<br/>simulated heartbeat & noise"]
    BOARD["Tester board rev 2.1<br/>Arduino Mega + relays"]
    JIG["Motorised jig<br/>magnet, shaker, limit switches"]
    PM(("Pacemaker"))
  end
  PC --> WAND
  WAND -->|"wireless telemetry"| PM
  PC --> OSC
  PC --> FG
  PC --> BOARD
  FG --> BOARD
  BOARD -->|"test loads, polarity,<br/>power, signal routing"| PM
  BOARD --> JIG
  JIG -->|"magnet / shake"| PM
  PM -->|"pacing pulses"| OSC
  PC --> XL[("Excel QC record<br/>+ backup copy")]
```

### One test run

```mermaid
flowchart TD
  A["Operator places pacemaker in the jig<br/>and starts: station + stage + tests"] --> B["Read the device through the wand"]
  B -->|"no answer"| X["Record: interrogation failed"]
  B --> C{"In shipping mode?"}
  C -->|"no, device has reset"| R["Record: device reset · stop"]
  C -->|"yes"| D["Program test settings"]
  D --> E{"Battery in range?"}
  E -->|"no"| F["Record battery FAIL"]
  E -->|"yes"| G{"Amplitude & leakage PASS?"}
  G -->|"no"| H["Record FAIL · skip the rest"]
  G -->|"yes"| I["Sensitivity · Rate · Pulse width · Impedance<br/>Magnet · Noise · Pulse shape · High amplitude<br/>Rate response · AV delay"]
  I --> J["Re‑check battery<br/>Back to shipping mode"]
  F --> J
  H --> J
  J --> K["PASS / FAIL + list of failed tests<br/>Excel column saved, backup copied"]
  X --> K
  R --> K
```

---

## Code structure

No code is published; this is how the project is organised.

| Layer | Module | Job |
|---|---|---|
| Launcher | `START-PM-TESTER.bat` + `start_pm.ps1` | One double‑click opens a console that lists every stage and test command |
| | GUI launcher v1.0 | Test buttons per model, launches Tester 1 / Tester 2, live output side by side |
| Test sequences | `TESTER_PM_PINNR.py` | Single chamber (8820 / 297): stage handling, test order, PASS/FAIL |
| | `Tester_PM_CHARAK.py` | Dual chamber, standard modes |
| | `Tester_PM_CHARAK_MVP.py` | Dual chamber with MVP modes |
| Device link | `serial_SMARTE_DR_wrapper.py` | Talks to the pacemaker through the wand: read every setting, program new values, read lead impedance, recover from telemetry errors |
| | `serial_crc_wrapper.py` | CRC‑16 checksum for every message |
| Instruments | `pyvisa_OSC_DR_PINNR_wrapper.py` | Oscilloscope: amplitude, rate, pulse width, pulse counting, raw waveform capture for edge and slew analysis, A‑to‑V delay |
| | `pyvisa_FG_wrapper.py` | Function generator over raw USB: finds the right unit by serial number, plays heartbeat bursts at a set size and rate |
| | `pyvisa_ARDUINO_wrapper.py` | Tester board: test loads, polarity, battery or supply power, signal routing, magnet jig moves |
| Firmware | `COMBINEDTESTERFIRMWARE.ino` | Arduino Mega: named relay commands, stepper moves with home and end limit switches. Shared with the Circuit Tester |
| Shared data | `Buffer_IO.py` | The device's current settings plus the tables that translate each setting to and from the pacemaker's internal codes |
| Reporting | `XLS_wrapper_*_PM.py` | Builds the QC form in Excel (one column per device), colours values, writes PASS/FAIL, makes a backup |
| Configuration | `config_t1.txt` / `config_t2.txt` | Which ports and instruments belong to station 1 or 2, so the same code runs both |

### Tester board command interface

The PC drives the tester board with short, human‑readable text commands, so every action can also be typed by hand while debugging:

| Command | Effect |
|---|---|
| `SET V_R500 ON` | Connect a 500 Ω load to the ventricle channel (also 350 Ω, 1 kΩ, open, short; `A_…` for the atrium) |
| `SET V_POL ON` / `OFF` | Unipolar or bipolar lead configuration |
| `SET ATIP_SW ON` | Route the atrial output to the sensing input (AV‑delay test) |
| `SET FUNC_gen_s_w_A ON` | Send the simulated heartbeat to the atrium instead of the ventricle |
| `BATTERY` / `PSU_POWER` | Power the device from its battery or from the supply |
| `HOME` | Drive the jig back to its home switch; replies `HOME POSITION REACHED` |
| `SPD0`…`SPD4`, `SINGLE HIGH1 HIGH` | Set motor speed; one move of a set length in a set direction (magnet in / out) |
| `S1` / `S2` | Start / stop continuous shaking for the rate‑response test |

### Engineering choices worth noting

- **One code base, two stations.** Instrument addresses live in a small config file per station.
- **Re‑run only what failed.** `… t1 4 p i rr` re‑runs pulse width, impedance and rate response; results land in the *same* Excel column as the device's full run.
- **Measurements that retry, not guess.** Every scope reading has fallbacks: alternative sample points, re‑triggering, re‑initialising the scope.
- **Programming is verified.** Each new setting is read back from the device and re‑sent if it did not take.
- **Safe Excel handling.** If the day's file is open on screen, the script stops with a clear message instead of losing data; every save is mirrored to a backup folder.

---

## Deployment

**Operator steps**
1. Double‑click the launcher (or open the GUI).
2. Place the pacemaker in the jig of Tester‑1 or Tester‑2 and lower the wand.
3. Start the run for the right stage, e.g. `TESTER_PM_PINNR.py t1 3 all`, or press *Launch T1*.
4. Watch live results; at the end the console prints PASS or the list of failed tests, and the jig moves to the loading position.

**Output:** one Excel file per day, per model, per station (e.g. `09-04-2026_8820_T1.xlsx`) in the station's log folder, plus a backup copy. Each device is one column; failed values are shown in red.

![Pacemaker tester GUI](../../images/gui/pacemaker-tester-gui.png)
*GUI launcher v1.0: choose tests per model, launch either station, see both outputs side by side.*

### Sample report (from the anonymised template)

| Test | Set value | Observed |
|---|---|---|
| Found in shipping mode | OK / FAIL | OK |
| Bipolar amplitude, bipolar mode (V) | 3.6 | 3.44 |
| Bipolar amplitude, unipolar output (leakage) | 0 | 0 |
| Rate (ppm) | 70 | 69.69 |
| Sensitivity, bipolar (mV) | 1.5 | 1.8 |
| Lead impedance (Ω) | 500 | 549 |
| Pulse width (ms) | 0.4 | 0.39 |
| Magnet rate (ppm) | 96 | 95.82 |
| Noise, pace count at 11 Hz | count | 5 |
| Slew rate | 0.5 – 3.0 | 2 |
| Rate response (ppm) | > 70 | 90.51 |
| **Final result** | | **PASS** |

---

## How it evolved

| Version | What changed |
|---|---|
| Tester board rev 1.0 (Jul 2025) | Single chamber only; Arduino shield with 7 relays ([board](../../hardware/#tester-board-rev-10-single-chamber)) |
| Separate "Tester 1 / Tester 2 / Circuit" scripts (mid‑2025 – Feb 2026) | One folder per station and per product |
| Tester board rev 2.1 (Jan 2026) | Single + dual chamber, separate atrial and ventricular load banks, signal routing for AV‑delay tests ([board](../../hardware/#tester-board-rev-21-dual-chamber)) |
| Final combined tester (Apr 2026) | One code base for all models and both stations; config files per station; MVP support |
| 3.1 V battery variant | Same tester; battery limits chosen automatically from the serial‑number range |
| Experiment: binary‑search sensitivity | A faster way to find the sensing threshold by halving the search range; kept as an experiment |

**In production:** 91 full test runs across both stations in a two‑day sample of the logs (9–11 April 2026).
