# Final Pacer Logger

[← Back to overview](../../README.md)

**In one sentence:** a jig with a camera and a programming wand that photographs each sterile pacemaker box, reads the label with OCR and barcode scanning, reads the device inside wirelessly, and only passes the box if the label, the barcode and the device all agree.

![What the logger camera sees](../../images/pacer-logger/label-camera-view.jpg)
*The camera's view of a box label. Serial number, lot number, barcode, expiry and manufacturing dates are hidden here; the logger reads them.*

| | |
|---|---|
| **Status** | In production since April 2026 |
| **Built with** | Python · OpenCV · EasyOCR · pyzbar · pySerial · openpyxl · the wand driver from the [Pacemaker Tester](../pacemaker-tester/) · packaged as one `.exe` with PyInstaller |
| **Size** | ~500 lines of Python for the logger + ~380 for the GUI, plus the shared wand driver |
| **In production** | Every box verified before shipping, with its label photo stored for traceability |

---

## Why it was needed

The last step before shipping is the riskiest place for a mix‑up: a box whose label does not match the device inside, or a device that was not returned to its shipping settings. Checking by eye and by hand‑written log is slow and depends on the person doing it.

## The jig

The programming wand is mounted on top of the jig. The operator slides a sealed box underneath, and the camera faces the label on the box side. Nothing is opened: the wand reads the pacemaker through the packaging.

## How one box is checked

```mermaid
flowchart TD
  S["Start the batch with its lot number"] --> P["Box placed in the jig · operator presses SPACE"]
  P --> CAP["Photo saved with a time stamp"]
  CAP --> INT["Wand reads the device<br/>(up to 4 attempts)"]
  CAP --> OCR["Image clean‑up → OCR + barcode"]
  OCR --> EX["Pick out serial, lot, model,<br/>expiry date, manufacturing date"]
  INT --> CMP{"Everything matches?"}
  EX --> CMP
  CMP -->|"yes"| PASS["PASS"]
  CMP -->|"no"| FAIL["FAIL + list of the failed conditions"]
  PASS --> LOG["One Excel row: label data, device data,<br/>photo file name, result"]
  FAIL --> LOG
  LOG -->|"R = retest"| RT["Re‑check and overwrite the same row"]
```

**PASS needs all of:**
- serial on the label text = serial in the barcode = serial read from the device
- lot on the label = the batch the operator started
- battery in range
- the device in its shipping settings (mode, amplitude, pulse width, sensitivity, rate, polarities, and AV delays for dual chamber)

### Reading a small printed label reliably

- **Image clean‑up:** contrast and brightness lift, noise filter, sharpening, histogram equalisation, then a crop to the label band and a 3× enlargement before OCR.
- **Text repair:** OCR confuses look‑alike characters, so the lot number is cleaned with rules (O→0, I→1, S→5, Z→7, Q→0) and must match the lot format.
- **Cross‑checks:** the serial is accepted only if the label text and the barcode agree.

---

## Code structure

| Part | Job |
|---|---|
| `main.py` → **`PreShippingVerification.exe`** | GUI v1.0 "Pre‑Shipping Verification" (Tkinter): lot number entry, Start / Stop, Capture and Retest buttons, live camera pane, colour‑coded output log. On Start it runs the same `.exe` again in logger mode as a separate process, then shows that process's camera frames and messages |
| `FINAL_PACER_LOGGING.py` → `.enc` | Camera loop and keys (SPACE capture, R retest, ESC exit), OCR, barcode, field extraction, pass rules, Excel logging |
| `serial_SMARTE_DR_wrapper.py`, `serial_crc_wrapper.py`, `Buffer_IO.py` | Shared wand driver: reads and decodes every device setting |
| `Encrypt.py` + `build.bat` + `PreShippingVerification.spec` | Encodes the logger into a `.enc` file and packages the GUI, wand driver and EasyOCR package as one windowed `.exe` with PyInstaller |
| `START-PM-TESTER.bat` + `start_pm.ps1` | Console launcher with instructions (`start <lot number>`), for running from source on the development PC |

---

## Deployment

In the GUI (v1.0) the operator types the batch's lot number and presses Start, and the live camera appears on the right. Then they press SPACE (or Capture) for each box, and R to retest the last one. Results stream into the output log on the left.

![Final Pacer Logger while a lot is being checked, placeholder data](../../images/gui/final-pacer-logger-gui-running.jpg)
*The GUI during a lot, with placeholder data (lot `LOT-01`). The camera view on the right is a real label photo with the serial number, barcode, lot and dates covered. For every box the output log shows:*
- *the name of the saved photo;*
- *the label data read from it: barcode, serial number, lot, expiry, manufacturing date and model;*
- *PASS or FAIL.*

*Box SN‑09 failed. The log lists each wrong setting, with only the value it found in red: atrial pacing polarity UNIPOLAR, and post‑pacing AV delay 170 instead of 160. The box is still written to the log, marked FAIL ("LOG SUCCESSFUL" means the row was saved). Settings follow the made‑up values of the [sample log](../../sample-reports/#final-pacer-logger-one-row-for-every-box).*

**Output:** one master `PACER_LOG.xlsx` (27 columns: date, time, photo name, label fields, every device setting, result) and a `PACER CAPTURE LOG` folder with every label photo, so any shipped box can be traced back to its picture.

**[See a 23‑box sample of the log, with the matching label photos →](../../sample-reports/#final-pacer-logger-one-row-for-every-box)**

### Release to the production PC

The shipping‑area PC never holds the source. It gets `PreShippingVerification.exe` and the encoded `FINAL_PACER_LOGGING.enc`, next to the `FINAL PACER LOGS` folder (the master log and every label photo). That folder is kept between releases. To update it: change and test on the development PC → `build.bat` → copy the new `.exe` and `.enc` over. This one is built with PyInstaller rather than Nuitka. See [how releases work](../../README.md#how-the-software-reaches-the-shop-floor).
