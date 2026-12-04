# Battery Tester

[← Back to overview](../../README.md)

**In one sentence:** a 16‑channel board and a Python logger that measure pacemaker batteries under a 100 kΩ load before and after a drain period, lot by lot, and flag any battery outside its voltage window.

![Battery test board](../../images/boards/battery-test-board.jpg)
*Battery test board (Apr 2026): 16 screw‑terminal channels, each with its own load resistor, an Arduino Nano and two 16‑channel multiplexers.*

| | |
|---|---|
| **Status** | In use |
| **Battery types** | Two chemistries with different nominal voltages (3.3 V and 2.8 V), each with its own pass window |
| **Built with** | Python · pySerial · openpyxl · Arduino Nano firmware · custom PCB |
| **Size** | ~380 lines of Python + ~100 lines of firmware |

---

## How it works

- **Hardware:** one multiplexer switches the battery's positive side to the Nano's analog input, a second switches its ground; both share the same select lines, so they always point at the same battery. Each channel sits on its own load resistor.
- **PRE stage** (`… HCB PRE1`): the operator enters the lot number, how many batteries are connected and each battery's serial number; every voltage is measured and logged.
- **POST stage** (`… HCB POST1`): the logger finds that lot's file by itself, reuses the serial numbers from the matching PRE stage, and measures again.
- **Pass/fail:** each voltage is checked against the window for that battery type and coloured red if it is outside.

```mermaid
flowchart LR
  PRE["PRE n<br/>lot · count · serials"] --> M1["Measure 1 … 16"]
  M1 --> X[("Excel per lot:<br/>a dated column pair per stage")]
  X --> WAIT["Drain period"]
  WAIT --> POST["POST n<br/>serials reused automatically"]
  POST --> M2["Measure again"]
  M2 --> X
```

## Code structure

| Part | Job |
|---|---|
| `BATTERY_TESTER.py` | Command‑line stages, lot files, measurements, pass windows, Excel layout with dated stage columns |
| `battery_tester_mux.ino` | Nano firmware: selects a channel on both multiplexers and averages eight ADC readings per battery |
| `start.bat` | Launcher with the operator instructions |
