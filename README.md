# Medical Device Test & Production Systems

**Aseem Jain** · Research and Development Engineer · Implantable pacemakers
<!-- TODO: add your LinkedIn / email / location here -->

I design the electronics and write the software that test implantable pacemakers on a real production line: automated test benches, a 128‑channel burn‑in system, label‑traceability tools, and the PCBs behind them. Everything in this portfolio is **running in production or was fabricated and tested** at Shree Pacetronix Ltd., Indore, India.

> **Documentation only.** This repository explains what each system does and how it is built.
> It contains **no source code, design files or test limits**. The [sample reports](sample-reports/) show the exact formats the testers write, filled with **placeholder data**: every value, serial number, model name and date is anonymized or changed, and tolerances are hidden. **They are not real test data.**

![Pacemaker auto-test bench: two test stations sharing one PC](images/benches/pacemaker-test-bench.jpg)

---

## In plain words

Before a pacemaker can be implanted in a patient, it is tested again and again: when its circuit is built, after each assembly step, every day for several days inside a 37 °C "burn‑in" oven, and once more when its box is labelled. Done by hand, that means reading values off an oscilloscope, typing them into paper forms and hoping nothing gets missed.

I built systems that do these checks **automatically**. A computer talks to the pacemaker wirelessly, measures every pulse it produces, decides PASS or FAIL, and saves a ready‑to‑sign Excel record for every device. The operator places the device and presses one button.

New to pacemakers? Start with **[How a pacemaker is built, and where my tools check it →](production-line.md)**

---

## The systems

| System | What it does | Status |
|---|---|---|
| [**Pacemaker Tester (QC1)**](systems/pacemaker-tester/) | Full electrical test of finished pacemakers at 4 production stages, for single‑ and dual‑chamber models | In production · 2 stations |
| [**Circuit Tester (QC2)**](systems/circuit-tester/) | Tests bare pacemaker circuits before assembly and measures current draw after every test | In production · 2 stations |
| [**Burn‑In System**](systems/burn-in-system/) | Checks up to 128 pacemakers inside a 37 °C oven, every day, without opening the door | In production |
| [**Final Pacer Logger**](systems/final-pacer-logger/) | A camera reads the box label, the wand reads the device inside; both must match before shipping | In production |
| [**Battery Tester**](systems/battery-tester/) | 16‑channel drain test for incoming pacemaker batteries, lot by lot | In use |
| [**Device Log Converter**](systems/log-converter/) | Unpacks nested ZIP archives of device logs and merges them into one Excel master | In use |
| [**Hardware designs**](hardware/) | 15 PCBs: tester boards, burn‑in boards, programming wand, BLE pacer, DBS test board, ASIC jig and more | Fabricated / designed |
| [**Sample reports**](sample-reports/) | Excel files in the exact format the testers and the shipping logger write, for every pacemaker type, with failures in red (placeholder data) | 11 files to download |

### By the numbers

- **1000+** pacemakers tested
- **400+** circuits tested
- **3** pacemaker types × **4** production stages on one test platform
<!-- TODO: add before/after numbers, e.g. "minutes per device: X by hand → Y automated" -->

---

## Where the systems sit on the production line

```mermaid
flowchart LR
  BAT["Battery arrives"] --> BT["Battery Tester"]
  CKT["Circuit built"] --> QC2["Circuit Tester · QC2"]
  BT --> ASM
  QC2 --> ASM["Assembly steps<br/>(soldering, welding, epoxy)"]
  ASM --> QC1A["Pacemaker Tester · QC1<br/>stages 1 – 3"]
  QC1A --> BI["Burn‑In System<br/>37 °C oven, daily checks"]
  BI --> QC1B["Pacemaker Tester · QC1<br/>stage 4"]
  QC1B --> FPL["Final Pacer Logger<br/>label vs device"]
  FPL --> SHIP["Ships to hospital"]
```

---

## How the software reaches the shop floor

The four production systems (Pacemaker Tester, Circuit Tester, Burn‑In System, Final Pacer Logger) are all released the same way. **The source code stays on the development PC.** The production PCs only get a compiled program.

```mermaid
flowchart LR
  subgraph DEV["Development PC"]
    SRC["Python source<br/>GUI · test sequences · drivers"]
    ENC["Encrypt.py<br/>test sequence → .enc file"]
    BLD["build.bat<br/>GUI + drivers → one .exe"]
    SRC --> ENC
    SRC --> BLD
  end
  subgraph PROD["Production PC"]
    EXE["Tester .exe"]
    SEQ["Encoded test sequence (.enc)"]
    CFG["Station config files"]
    LOGS[("Excel logs")]
    EXE -->|"decoded in memory<br/>when a run starts"| SEQ
    EXE --> LOGS
  end
  ENC -->|"copy release folder"| SEQ
  BLD -->|"copy release folder"| EXE
```

- **Prove it on the bench, then release.** Changes are made and tried on the development PC, running straight from source. One `build.bat` then does three things. It encodes the test sequences into `.enc` files. It compiles the GUI and every instrument, device and report module into a single `.exe`: Nuitka for the three testers, PyInstaller for the camera‑based logger. Then it collects the release folder.
- **The production PC gets only the release:** the `.exe`, the encoded test sequences and each station's config file. There are no `.py` files that anyone on the floor could open or edit. To update a station, I copy the new release over the old one. The Excel logs and station settings stay in place.
- **One process per station.** When the operator presses *Launch*, the GUI starts a second copy of its own `.exe` in tester mode for that station. That copy decodes the test sequence in memory, runs it, and streams its output back into the GUI. *Stop* ends only that station's run.
- **What the encoding is for.** A per‑project XOR key keeps validated test logic from being read or changed by accident on the shop floor. It is a tamper deterrent, not strong cryptography.

Details for each system: [Pacemaker Tester](systems/pacemaker-tester/#release-to-the-production-pc) · [Circuit Tester](systems/circuit-tester/#release-to-the-production-pc) · [Burn‑In System](systems/burn-in-system/#release-to-the-production-pc) · [Final Pacer Logger](systems/final-pacer-logger/#release-to-the-production-pc)

---

## Gallery

<table>
<tr>
<td width="50%"><a href="systems/circuit-tester/"><img src="images/benches/circuit-test-bench.jpg" alt="Circuit tester bench"></a><br><b>Circuit Tester bench</b>: two pogo‑pin jigs, two stations</td>
<td width="50%"><a href="systems/burn-in-system/"><img src="images/burn-in/burn-in-oven.jpg" alt="Burn-in oven with relay boards"></a><br><b>Burn‑in oven</b>: relay boards on every shelf</td>
</tr>
<tr>
<td><a href="hardware/#tester-board-rev-21-dual-chamber"><img src="images/boards/tester-rev2-1-top.jpg" alt="Tester board rev 2.1"></a><br><b>Tester board rev 2.1</b>: single + dual chamber</td>
<td><a href="hardware/#programming-wand-20"><img src="images/boards/wand-2-assembled.jpg" alt="Programming wand 2.0" height="300"></a><br><b>Programming wand 2.0</b>: into production on the first build</td>
</tr>
<tr>
<td><a href="systems/final-pacer-logger/"><img src="images/pacer-logger/label-camera-view.jpg" alt="Label as seen by the logger camera"></a><br><b>Final Pacer Logger</b>: what the camera sees (identifiers hidden)</td>
<td><a href="hardware/#ble-pacemaker-6-layer"><img src="images/boards/ble-pacer-6-layer-pcb.jpg" alt="6-layer BLE pacer PCB"></a><br><b>6‑layer BLE pacemaker PCB</b>: fabricated</td>
</tr>
<tr>
<td><a href="systems/pacemaker-tester/#how-it-evolved"><img src="images/benches/pacemaker-tester-development.jpg" alt="Pacemaker Tester development bench"></a><br><b>Tester development bench</b>: jig, instruments, wand and tester board</td>
<td><a href="systems/burn-in-system/#how-it-evolved"><img src="images/burn-in/burn-in-v1-control-board.jpg" alt="First burn-in control board"></a><br><b>Burn‑in version 1</b>: the first control board, later replaced by relays</td>
</tr>
<tr>
<td><a href="sample-reports/#pacemaker-tester-qc1-one-form-per-pacemaker-type"><img src="images/reports/qc1-single-chamber-t1.png" alt="QC1 Excel form written by the Pacemaker Tester"></a><br><b>Pacemaker Tester report</b>: one column per device, failures in red (placeholder data)</td>
<td><a href="sample-reports/#burn-in-system-one-master-sheet--one-log-per-pacemaker"><img src="images/reports/burn-in-master-top.png" alt="Burn-in master sheet"></a><br><b>Burn‑in master sheet</b>: Day 1 … Day 10 for every channel (placeholder data)</td>
</tr>
</table>

---

## Timeline

| When | Milestone |
|---|---|
| Jan 2025 | External temporary pacemaker board (INDUSR 1.0) designed |
| Feb 2025 | IS1871 BLE test board; Bluetooth link proven |
| Mar 2025 | 6‑layer BLE pacemaker PCB fabricated |
| Apr 2025 | **Programming wand 2.0**: OrCAD → Altium, released to production on the first iteration |
| Jul 2025 | **Tester board rev 1.0** (single chamber); first automated test scripts |
| Aug 2025 – Jan 2026 | DBS (deep brain stimulation) IPG test board, imported from OrCAD into Altium |
| Sep 2025 – Jan 2026 | PIC18 firmware for the temporary pacemaker |
| Oct 2025 | Burn‑in version 1: plain 24‑terminal L‑boards and a daisy‑chained control board, fabricated and tested |
| Nov 2025 | Burn‑in control board v1.1 designed (an indicator LED on every channel), not fabricated |
| Dec 2025 | **Burn‑in version 2**: relay L‑boards + external multiplexer board, fixing the shared‑reference errors of version 1 |
| Jan 2026 | **Tester board rev 2.1**: single + dual chamber on one board |
| Mar 2026 | Circuit Tester (QC2) in daily production use |
| Apr 2026 | Final combined Pacemaker Tester (QC1); Final Pacer Logger; battery test board |
| May – Jun 2026 | GUI launchers v1.0 for the Pacemaker, Circuit and Burn‑in testers. All four production systems now ship as compiled `.exe` releases, and the source stays on the development PC |

---

## Skills shown here

| Area | Tools and techniques |
|---|---|
| Test automation | Python · PyVISA (SCPI over USB) · pySerial · PyUSB · threading · openpyxl · Nordic PPK2 API |
| Device communication | Framed serial protocol with CRC‑16 to program and read pacemakers through a telemetry wand |
| Embedded firmware | Arduino (AVR) C++ · PIC18 with MPLAB X / XC8: timers, ADC, sleep modes, UART, serial command parsers, relay and multiplexer control, stepper motor with limit switches |
| Computer vision | OpenCV · EasyOCR · pyzbar barcode reading |
| PCB design | Altium Designer: 2‑ to 6‑layer boards, rigid‑flex, OrCAD → Altium migration, library management, DRC, Gerber and BOM output |
| Instruments | Digital oscilloscopes · arbitrary function generators · programmable power supply · power profiler |
| Production & quality | Multi‑stage QC forms, device traceability, operator‑proof launchers (PowerShell, GUI), automatic backups |
| Packaging & release | Nuitka (Python compiled to C, one `.exe`) · PyInstaller · batch build scripts · encoded test sequences loaded at run time · source on the development PC, compiled builds on the floor |

---

## Repository map

```
README.md                    ← you are here
production-line.md           ← how a pacemaker is built, for non‑engineers
systems/
  pacemaker-tester/          ← QC1: finished pacemakers, 4 stages
  circuit-tester/            ← QC2: bare circuits, current monitoring
  burn-in-system/            ← 128 channels inside a 37 °C oven
  final-pacer-logger/        ← camera + wand label verification
  battery-tester/            ← 16-channel battery drain test
  log-converter/             ← ZIP archives → Excel master
hardware/                    ← one card per PCB
sample-reports/              ← real Excel files from every tester and the shipping logger (cleaned)
images/                      ← photos, PCB renders, GUI screenshots, report previews
```

---

## Credits

- The serial driver for the programming wand grew out of an earlier in‑house test framework (2020–21); the CRC module comes from it unchanged. All test sequences, instrument drivers, hardware, firmware, reporting and the systems around them are my work.
- The burn‑in external board was co‑designed with a colleague (initials RS on the silkscreen).
<!-- TODO: confirm the credits above and add names if you want -->

<sub>Photos and screenshots are shown with identifying details (serial numbers, lot numbers, barcodes, documents) removed. The sample reports use the production formats with placeholder data only: every value, serial number, model name, date and time is anonymized or changed, and tolerances, battery voltages, lot numbers and document‑control numbers are hidden. They are not real test data.</sub>
