# Battery Tester

[← Back to overview](../../README.md)

**In one sentence:** a 16‑channel board and a Python logger that measure pacemaker batteries under a 100 kΩ load before and after at least 3 hours on that load, lot by lot, and flag any battery outside its voltage window.

![Battery test board](../../images/boards/battery-test-board.jpg)
*Battery test board (Apr 2026): 16 screw‑terminal channels, each with its own load resistor, an Arduino Nano and two 16‑channel multiplexers.*

| | |
|---|---|
| **Status** | In use |
| **Battery types** | Two chemistries with different nominal voltages, each with its own pass window |
| **Built with** | Python · pySerial · openpyxl · Arduino Nano firmware · custom PCB |
| **Size** | ~380 lines of Python + ~100 lines of firmware |

---

## How it works

- **Hardware:** one multiplexer switches the battery's positive side to the Nano's analog input, a second switches its ground; both share the same select lines, so they always point at the same battery. Each channel sits on its own load resistor.
- **PRE stage** (`… HCB PRE1`): the operator enters the lot number, how many batteries are connected and each battery's serial number; every voltage is measured and logged.
- **Load period:** the batteries stay connected to the 100 kΩ load for **at least 3 hours** between PRE and POST.
- **POST stage** (`… HCB POST1`): the logger finds that lot's file by itself, reuses the serial numbers from the matching PRE stage, and measures again. A battery that drops too far under load shows up here.
- **Pass/fail:** each voltage is checked against the window for that battery type and coloured red if it is outside.

```mermaid
flowchart LR
  PRE["PRE n<br/>lot · count · serials"] --> M1["Measure 1 … 16"]
  M1 --> X[("Excel per lot:<br/>a dated column pair per stage")]
  X --> WAIT["At least 3 h<br/>on the 100 kΩ load"]
  WAIT --> POST["POST n<br/>serials reused automatically"]
  POST --> M2["Measure again"]
  M2 --> X
```

## Demo run

The battery tester has no GUI: the operator runs it from the PowerShell window that `start.bat` opens, which first prints the instructions. The demo below is the real script and launcher talking to a **simulated battery board**, with all 16 channels in use. Everything in it is a placeholder: the voltages, the battery's nominal voltage (shown as 3.6 V) and its pass window, the serial numbers and the lot number. Besides those values, the only changes for the demo were the log folder path and a shorter console prompt.

**PRE1: before the load period**

![Battery tester PRE1 run in PowerShell, 16 batteries, placeholder data](../../images/battery-tester/console-pre1.png)
*The operator types the lot number, how many batteries are connected (1 to 16) and each battery's serial number. Each voltage is measured as soon as its serial number is entered.*

**POST1: at least 3 hours later**

![Battery tester POST1 run in PowerShell, 16 batteries, placeholder data](../../images/battery-tester/console-post1.png)
*3 h 12 min later, with the batteries on the 100 kΩ load the whole time, POST1 needs no typing. It finds the lot's file, reuses the serial numbers from PRE1 and measures every battery again. Battery 4 has dropped to 3.31 V.*

![Battery log Excel file after PRE1 and POST1, placeholder data](../../images/battery-tester/battery-log.png)
*The lot's Excel file: one column pair (serial number, voltage) per stage, with each stage's time: PRE1 at 10:15 and POST1 at 13:27. Battery 4's 3.31 V is outside the pass window, so the logger coloured it red. The date is hidden.* [Download the Excel file](../../sample-reports/battery-tester/Battery_Measurements_HCB_LOT-01.xlsx)

## Code structure

| Part | Job |
|---|---|
| `BATTERY_TESTER.py` | Command‑line stages, lot files, measurements, pass windows, Excel layout with dated stage columns |
| `battery_tester_mux.ino` | Nano firmware: selects a channel on both multiplexers and averages eight ADC readings per battery |
| `start.bat` | Launcher with the operator instructions |
