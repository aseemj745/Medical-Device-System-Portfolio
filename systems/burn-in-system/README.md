# Burn-In System

[← Back to overview](../../README.md)

**In one sentence:** relay boards inside a 37 °C oven connect up to 128 pacemakers, one at a time, to an oscilloscope outside, so every device can be checked every day without opening the door, and every result lands in that device's own log.

<table>
<tr>
<td width="50%"><img src="../../images/burn-in/burn-in-oven.jpg" alt="Burn-in oven"></td>
<td width="50%"><img src="../../images/burn-in/burn-in-wiring.jpg" alt="Pacemakers wired to an L-board inside the oven"></td>
</tr>
<tr>
<td>The oven: an L‑shaped relay board on each shelf</td>
<td>Inside: each pacemaker wired to its own relay channel (devices blurred)</td>
</tr>
</table>

| | |
|---|---|
| **Status** | In production |
| **Capacity** | 4 ports × 32 channels = 128 channels (a dual‑chamber pacemaker uses two: atrium and ventricle) |
| **Built with** | Python · PyVISA · PyUSB · pySerial · openpyxl · Arduino Nano firmware · 2 custom PCBs · compiled to one `.exe` with Nuitka |
| **Size** | ~1,300 lines of Python + ~180 lines of firmware |
| **In production** | Daily automated checks for every pacemaker in burn‑in (1000+ pacemakers tested across the systems) |

---

## Why it was needed

Burn‑in runs new pacemakers for days at body temperature so early failures appear in the factory, not in a patient. Checking them meant opening the oven and probing each device by hand, every day: slow, and it disturbs the temperature the test depends on.

## The hardware

```mermaid
flowchart LR
  PC["PC<br/>Burn In Tester .exe"] -->|"USB serial"| EXT
  PC -->|"USB"| OSC["Oscilloscope"]
  PC -->|"USB"| FG["Function generator"]
  subgraph OUT["Outside the oven"]
    EXT["External board<br/>Arduino Nano + 8 × 16‑channel multiplexers"]
  end
  OSC --- EXT
  FG --- EXT
  subgraph OVEN["Inside the 37 °C oven"]
    L1["L‑board J1 · 32 relays"]
    L2["L‑board J2 · 32 relays"]
    L3["L‑board J3 · 32 relays"]
    L4["L‑board J4 · 32 relays"]
    P(("Pacemakers"))
  end
  EXT -->|"DB37 cable"| L1
  EXT -->|"DB37 cable"| L2
  EXT -->|"DB37 cable"| L3
  EXT -->|"DB37 cable"| L4
  L1 --> P
  L2 --> P
  L3 --> P
  L4 --> P
  PC --> XL[("One Excel log per device<br/>+ master Day 1–10 table")]
```

- **L‑board** (inside the oven): 32 relays and screw terminals in an L shape that fits the shelf, one DB37 connector.
- **External board** (outside): Arduino Nano, two 16‑channel multiplexers per port, four DB37 ports, BNC connectors to the scope and the function generator.
- **Only one relay is on at a time.** Every command first switches everything off, then selects the next channel, so two pacemakers are never connected to the instruments together.

<table>
<tr>
<td width="25%"><img src="../../images/burn-in/l-board-top.jpg" alt="L-board top"></td>
<td width="25%"><img src="../../images/burn-in/l-board-bottom.jpg" alt="L-board bottom"></td>
<td width="25%"><img src="../../images/burn-in/external-board-top.jpg" alt="External board top"></td>
<td width="25%"><img src="../../images/burn-in/external-board-bottom.jpg" alt="External board bottom"></td>
</tr>
<tr><td>L‑board, top</td><td>L‑board, bottom</td><td>External board, top</td><td>External board, bottom</td></tr>
</table>

**Relay board commands** (Arduino firmware):

| Command | Effect |
|---|---|
| `J1 5` | Connect channel 5 on port J1 |
| `REL 70` | Connect absolute channel 70 (of 0–127) |
| `ALL OFF` | Disconnect everything |

---

## How a daily run works

```mermaid
flowchart TD
  M["Operator fills the master sheet once:<br/>port · channel · model · serial number"] --> R["Daily: RUN ALL<br/>(or one port, or chosen channels)"]
  R --> N["Next filled row in the master sheet"]
  N --> S["Switch that channel's relay on"]
  S --> A{"Amplitude PASS?"}
  A -->|"no"| F["Record FAIL"]
  A -->|"yes"| T["Pulse width · Sensing range (low – high) · Rate"]
  T --> W["Write today's column in the device's own log"]
  F --> W
  W --> O["All relays off"]
  O -->|"more devices"| N
  O -->|"done"| SUM["Print failed devices<br/>Fill the master sheet's Day 1 … Day 10 PASS/FAIL table"]
```

- **One log file per device**, one column per day. A dual‑chamber device keeps its atrial and ventricular results in the *same* file, in the same day's column.
- **Re‑runs don't add a day.** "RUN ALL" opens a new day's column; re‑running a port or a few channels overwrites today's column.
- **New devices are protected.** A device that has never had a full run cannot be re‑run on its own, so day counts stay correct.
- **Instrument recovery.** If the USB function generator drops out, the script reconnects it and retries before giving up on that device.

### What the logs look like

<table>
<tr>
<td width="50%"><img src="../../images/reports/burn-in-master-top.png" alt="Burn-in master sheet"></td>
<td width="50%"><img src="../../images/reports/burn-in-j4-13-sc.png" alt="Burn-in log for one pacemaker"><br><br><img src="../../images/reports/burn-in-j2-25-dc.png" alt="Burn-in log for a dual-chamber pacemaker"></td>
</tr>
<tr>
<td>The master sheet: one row per channel, Day 1 … Day 10 PASS/FAIL, failures in red</td>
<td>One log per pacemaker, a column per day. Top: a single‑chamber pacemaker that starts failing on day 2. Bottom: a dual‑chamber pacemaker with its atrium and ventricle in one file</td>
</tr>
</table>

These samples keep the real log layout with placeholder data: every value, serial number and model name is changed, and tolerances are hidden. **[See all burn‑in sample files →](../../sample-reports/#burn-in-system-one-master-sheet--one-log-per-pacemaker)**

---

## How it evolved

### Version 1 (October 2025): plain L-boards and a daisy-chained control board

<table>
<tr>
<td width="50%"><img src="../../images/burn-in/burn-in-v1-control-board.jpg" alt="First burn-in control board"></td>
<td width="50%"><img src="../../images/burn-in/burn-in-v1-on-bench.jpg" alt="First burn-in control board on the test bench"></td>
</tr>
<tr>
<td>The first control board. Two copies of one design on the panel: the Arduino Nano is fitted only on the first board, and the P_IN / P_OUT side connectors chain it to the next</td>
<td>Version 1 being tested on the bench with the oscilloscope, programming wand and bench supply</td>
</tr>
</table>

- **L‑board:** a plain board with **24 screw terminals and no relays**. A DB25 cable carried the 24 pacemaker signals plus **one common reference (ring) shared by every pacemaker** on that board.
- **Control board:** an Arduino Nano and multiplexers picked one of the 24 channels and sent it to the oscilloscope and function generator over BNC.
- **Daisy chain:** the same PCB was made for every board. The Arduino sat on the first one, and two side cables chained up to **4 boards**, which the Arduino scanned one after another.
- **What went wrong:** because every pacemaker on a board shared the same reference, the readings were disturbed. The tester showed **absurd rate numbers and wrong pulse widths**, and **single‑ and dual‑chamber pacemakers could not be put on the same board**.

<table>
<tr>
<td width="50%"><img src="../../images/burn-in/burn-in-v1-control-board-top.jpg" alt="Version 1 control board, top render"></td>
<td width="50%"><img src="../../images/burn-in/burn-in-v1-control-board-bottom.jpg" alt="Version 1 control board, bottom render"></td>
</tr>
<tr>
<td>Version 1 control board in Altium, top: DB25 input, 24 channels, Arduino Nano, BNC outputs to the scope and function generator</td>
<td>Bottom side, with the P_IN / P_OUT connectors that chain the boards</td>
</tr>
</table>

### Version 1.1 (November 2025): an LED on every channel, designed but not fabricated

<img src="../../images/burn-in/burn-in-v1.1-control-board-top.jpg" width="60%" alt="Version 1.1 control board with LED indicators, top render">

- The same control board with an **indicator LED on each of the 24 channels** (D1–D24, each with its own resistor).
- Designed in November 2025 (silkscreen 21/11/2025) but **not fabricated**: version 2 followed a month later.

### Version 2 (December 2025): a relay for every pacemaker

![The relay burn-in board under development](../../images/burn-in/burn-in-v2-development.jpg)
*Version 2 under development: the new relay L‑board with pacemakers connected, the programming wand, and the laptop running the test script (screen blurred).*

- **A relay per channel:** every channel on the new L‑board has its own relay, so only the pacemaker being measured is connected to the instruments and all the others are disconnected. This removed the shared‑reference problem. The rate and pulse‑width readings became correct, and single‑ and dual‑chamber pacemakers can now share a board.
- **One external board instead of a chain:** a single board outside the oven (Arduino Nano, 8 × 16‑channel multiplexers, 4 DB37 ports) drives all four L‑boards. That gives **4 × 32 = 128 channels**, up from 4 × 24 = 96.

---

## Code structure

| Module | Job |
|---|---|
| `main.py` → **`Burn In Tester.exe`** | GUI launcher v1.0. Each run starts the same `.exe` again in tester mode, which decodes the burn‑in sequence and runs it, streaming output into that tester's pane |
| `TESTER_PM_BURN_IN.py` → `.enc` | Reads the master sheet, picks devices, runs the checks, decides PASS/FAIL |
| `XLSX_wrapper_BURN_IN.py` | Creates the master sheet and per‑device logs, manages day columns, builds the Day 1–10 summary |
| `pyvisa_ARDUINO_wrapper.py` | Sends relay commands to the external board |
| `OSC_wrapper.py`, `FG_wrapper.py` | Oscilloscope and function generator, tuned for burn‑in signal levels |
| `BURN_IN_TESTER_WITH_PORT_SEPARATION.ino` | Nano firmware: maps 128 channels onto 8 multiplexers with shared select lines and one enable per multiplexer |
| `START-PM-BURN-IN-TESTER.bat` + `start_pm.ps1` | Console launcher with the operator instructions, for running from source on the development PC |
| `Encrypt.py` + `build.bat` | Encodes the burn‑in sequence into a `.enc` file and compiles the GUI and drivers into one `Burn In Tester.exe` (Nuitka) |

![Burn-in tester GUI](../../images/gui/burn-in-tester-gui.png)
*GUI launcher v1.0: two burn‑in testers (ports J1 + J3 and J2 + J4); run everything or pick channels for a re‑run; live output per tester.*

### Release to the production PC

The oven PC never holds the source. It gets `Burn In Tester.exe` and the encoded `TESTER_PM_BURN_IN.enc`, which sit next to the `BURN IN TEST LOGS` folder (master sheet and per‑device logs). That folder is kept between releases. To update it: change and test on the development PC → `build.bat` → copy the new `.exe` and `.enc` over. See [how releases work](../../README.md#how-the-software-reaches-the-shop-floor).
