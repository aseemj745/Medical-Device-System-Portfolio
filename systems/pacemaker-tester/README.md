# Pacemaker Tester (QC1)

[← Back to overview](../../README.md)

**In one sentence:** an automated test bench that checks every finished pacemaker at four production stages: it programs the device wirelessly, measures every pulse with an oscilloscope, and writes a PASS/FAIL record to Excel.

![Pacemaker auto-test bench](../../images/benches/pacemaker-test-bench.jpg)
*Test Bench 3: two stations (Tester‑1 and Tester‑2) share one PC. Each station has an oscilloscope, a function generator, a programming wand, a tester board and a motorised jig.*

| | |
|---|---|
| **Status** | In daily production use, 2 stations |
| **Devices** | Single chamber pacemaker and single chamber rate‑responsive pacemaker · Dual chamber pacemaker, standard and MVP modes |
| **Stages** | 4 per device: after electronics assembly, after welding + leak test, after epoxy (before burn‑in), after burn‑in |
| **Built with** | Python · PyVISA · pySerial · PyUSB · openpyxl · Arduino Mega firmware · custom tester PCB · compiled to one `.exe` with Nuitka |
| **Size** | ~7,500 lines of Python + ~240 lines of firmware |

---

## Why it was needed

Each pacemaker passes through this test **four times**. By hand, an operator programs the device with a programmer, reads amplitude, rate and pulse width from the oscilloscope screen, moves a magnet by hand, and writes everything on a paper form. It is slow, varies between operators, and a single misread value is easy to miss.

## What it tests

| Check | What it means in plain words | Single | Dual |
|---|---|:---:|:---:|
| Shipping‑mode check | The device must arrive with pacing switched off; a device that has reset itself is caught | ✓ | ✓ |
| Battery | The battery voltage the device reports must be in range (one variant sets the limits by serial range, for a newer battery type) | ✓ | ✓ |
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
  PC["Bench PC<br/>Pacemaker Tester .exe"]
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
| Launcher | `main.py` → **`Pacemaker Tester.exe`** | GUI launcher v1.0: test buttons per model, launches Tester 1 / Tester 2, live output side by side. Each launch starts the same `.exe` again in tester mode for that station, which decodes the test sequence and runs it |
| | `START-PM-TESTER.bat` + `start_pm.ps1` | Console that lists every stage and test command, for running straight from source on the development PC |
| Test sequences | `TESTER_PM_SC.py` → `.enc` | Single chamber and single chamber rate‑responsive: stage handling, test order, PASS/FAIL |
| | `Tester_PM_DC.py` | Dual chamber, standard modes |
| | `Tester_PM_DC_MVP.py` → `.enc` | Dual chamber with MVP modes |
| Device link | `serial_SMARTE_DR_wrapper.py` | Talks to the pacemaker through the wand: read every setting, program new values, read lead impedance, recover from telemetry errors |
| | `serial_crc_wrapper.py` | CRC‑16 checksum for every message |
| Instruments | `pyvisa_OSC_wrapper.py` | Oscilloscope: amplitude, rate, pulse width, pulse counting, raw waveform capture for edge and slew analysis, A‑to‑V delay |
| | `pyvisa_FG_wrapper.py` | Function generator over raw USB: finds the right unit by serial number, plays heartbeat bursts at a set size and rate |
| | `pyvisa_ARDUINO_wrapper.py` | Tester board: test loads, polarity, battery or supply power, signal routing, magnet jig moves |
| Firmware | `COMBINEDTESTERFIRMWARE.ino` | Arduino Mega: named relay commands, stepper moves with home and end limit switches. Shared with the Circuit Tester |
| Shared data | `Buffer_IO.py` | The device's current settings plus the tables that translate each setting to and from the pacemaker's internal codes |
| Reporting | `XLS_wrapper_*_PM.py` | Builds the QC form in Excel (one column per device), colours values, writes PASS/FAIL, makes a backup |
| Configuration | `config_t1.txt` / `config_t2.txt` | Which ports and instruments belong to station 1 or 2, so the same code runs both |
| Build & release | `Encrypt.py` + `build.bat` | Encodes the two test sequences into `.enc` files and compiles `main.py`, with every driver and report module, into one `Pacemaker Tester.exe` (Nuitka). Then it collects the release folder ([how releases work](../../README.md#how-the-software-reaches-the-shop-floor)) |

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
- **Source stays on the development PC.** The bench runs a compiled `.exe` and encoded test sequences, so nothing on the floor can be opened and edited. Each station runs as its own process, so stopping one never touches the other.

---

## Deployment

**Operator steps**
1. Open **Pacemaker Tester.exe**.
2. Place the pacemaker in the jig of Tester‑1 or Tester‑2 and lower the wand.
3. Choose the model, stage and tests, then press *Launch T1* or *Launch T2*. On the development PC the same run can be started from source, e.g. `TESTER_PM_SC.py t1 3 all`.
4. Watch live results; at the end the console prints PASS or the list of failed tests, and the jig moves to the loading position.

**Output:** one Excel file per day, per model, per station (`DD-MM-YYYY_MODEL_T1.xlsx` or `_T2`) in the station's log folder, plus a backup copy. Each device is one column; failed values are shown in red.

### What the operator sees during a test

In the GUI launcher (v1.0) the operator chooses the stage and tests for each model and launches either station. Both stations run at the same time, each in its own output pane. The test sequence prints every reading as soon as it is measured, so the operator can follow the device from start to finish. The pictures below are the real GUI filled with **placeholder data**: the serial numbers are `SN-01` and `SN-02`, the readings use the same made‑up set values as the [sample reports](../../sample-reports/), and the battery voltage is shown as "hidden".

**While testing**

![Pacemaker tester GUI while two pacemakers are being tested, placeholder data](../../images/gui/pacemaker-tester-gui-live.png)
*T1 is testing a single chamber rate‑responsive pacemaker and has reached the sensitivity test. T2 is testing a dual chamber pacemaker, and the line "A Channel ‑ BIPOLAR 0.8 ‑ Low Sensitivity" already shows that one atrial sensing level failed.*

**When both runs are finished**

![Pacemaker tester GUI after both runs: T1 PASS, T2 FAIL, placeholder data](../../images/gui/pacemaker-tester-gui-results.png)
*T1 ends with **PASS**. T2 still runs every test, then ends with **FAIL** and "Failed Test/s: SENSITIVITY TEST", so the operator knows what to look at before a re‑test.*

**How to read a pane**
- The grey header shows the station and the command the GUI sent. For example, `sc t1 ooo 3 all` means single chamber, Tester 1, stage 3 (after epoxy, before burn‑in), all tests.
- The model and serial number come from interrogating the pacemaker. The OOO check makes sure the pacemaker starts in its parked (OOO) mode, and at the end it is programmed back to OOO.
- Each test prints "Started", then one line for each measured value, then "ended".
- Green lines are passes, such as the battery check and the final PASS. When a reading fails, only its value turns red (for example "Low Sensitivity ‑ 0.4"), so the operator sees straight away which reading failed and by how much. The final FAIL and the list of failed tests are red too.
- At the end the verdict is printed next to the model, serial number and time, so it can't be mixed up with the next device. "✓ Completed successfully" only means the run finished. The device's result is the PASS or FAIL line above it.
- Every value on screen is also written to that day's Excel file ([see the sample reports](../../sample-reports/)).

### Failures and re‑tests

![Pacemaker tester GUI showing two failures and how each is repeated, placeholder data](../../images/gui/pacemaker-tester-gui-retest.png)
*Two ways to repeat a test. On T1 a single chamber pacemaker (SN‑03) reads 4.31 for bipolar amplitude. When the amplitude fails, the tester skips every other test and ends with FAIL. The operator re‑seats the pacemaker and runs All Tests again; the new run is in progress and the amplitude now passes. On T2 the dual chamber pacemaker from the run above (SN‑02) failed one sensitivity level. The operator selects only* Sensitivity *on the dual chamber card and launches T2 again. The command becomes `dc t2 ooo 3 s`, only the sensitivity levels are measured, and this time they all pass.*

**How a test is repeated**
1. Read the red value and the "Failed Test/s" line to see what failed.
2. Re‑seat the pacemaker or check the wand if needed.
3. Either select only the failed test (or tests) on the same card, or keep All Tests, and launch the same station again.
4. A run of only the selected tests writes into the same column of that day's Excel form, so the device keeps one column. A full All Tests run starts a new column, and the form then shows the failed attempt and the re‑test side by side.

### Release to the production PC

The production PC never holds the source. Its folder contains only:

| File | What it is |
|---|---|
| `Pacemaker Tester.exe` | The GUI and all drivers, compiled |
| `TESTER_PM_SC.enc` | Single‑chamber test sequence, encoded |
| `Tester_PM_DC_MVP.enc` | Dual‑chamber test sequence, encoded |
| `config_t1.txt`, `config_t2.txt` | Each station's ports and instruments |
| `Test Logs TESTER 1/`, `Test Logs TESTER 2/` | The daily Excel files, kept between releases |

**Updating it:** change and test the code on the development PC → run `build.bat` → copy the new `.exe` and `.enc` files over the old ones. Logs and station config are untouched. See [how releases work](../../README.md#how-the-software-reaches-the-shop-floor).

### Sample report

![QC1 form for a single chamber pacemaker, placeholder data](../../images/reports/qc1-single-chamber-t1.png)
*A QC1 form in the real production layout, filled with placeholder data: one column per device, failures in red, and a failed device re‑tested in the next column. The real form prints a tolerance next to every set value so the operator can compare each reading; the sample shows "hidden" instead.*

**[See the sample forms for every pacemaker type →](../../sample-reports/#pacemaker-tester-qc1-one-form-per-pacemaker-type)**

---

## How it evolved

![Pacemaker Tester during development](../../images/benches/pacemaker-tester-development.jpg)
*The development bench: motorised magnet jig (left), function generator, bench supply, programming wand, the tester board with its relays, oscilloscope and multimeter. Screen and papers blurred.*

| Version | What changed |
|---|---|
| Tester board rev 1.0 (Jul 2025) | Single chamber only; Arduino shield with 7 relays ([board](../../hardware/#tester-board-rev-10-single-chamber)) |
| Separate "Tester 1 / Tester 2 / Circuit" scripts (mid‑2025 – Feb 2026) | One folder per station and per product |
| Tester board rev 2.1 (Jan 2026) | Single + dual chamber, separate atrial and ventricular load banks, signal routing for AV‑delay tests ([board](../../hardware/#tester-board-rev-21-dual-chamber)) |
| Final combined tester (Apr 2026) | One code base for all models and both stations; config files per station; MVP support |
| GUI launcher and compiled release (May 2026) | GUI v1.0 and all drivers compiled into one `.exe`; test sequences shipped encoded; source kept on the development PC |
| Second battery variant | Same tester; battery limits chosen automatically from the serial‑number range |
| Experiment: binary‑search sensitivity | A faster way to find the sensing threshold by halving the search range; kept as an experiment |

**In production** on both stations: 1000+ pacemakers tested.
