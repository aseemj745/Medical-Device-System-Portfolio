# Sample Reports: what the testers write

[← Back to overview](../README.md)

**In one sentence:** every tester writes its results straight into Excel. These are real files from the production line: a QC form for each model on each tester, the burn‑in logs, and the Final Pacer Logger's shipping log. You can see exactly what the operator and the QA auditor see.

Each file here is a cleaned **copy** of a real log; the originals were not changed. Every file can be downloaded, and every one has a picture so you can see it without opening Excel.

> **All serial numbers on this page, in the pictures and in the downloadable files are placeholders** (`SN-01`, `SN-001` …, also in the burn‑in file names), not real device serial numbers. Lot numbers, dates, battery voltages and tolerances are hidden.

| Kept as in production | Removed or hidden in this public copy |
|---|---|
| Company name, address and form title | The format‑number / revision line (the document‑control number of the QC format, used for FDA‑level QC/QA audits) |
| Model number | **Serial numbers**, replaced by placeholders `SN-01`, `SN-02` … (the same device keeps the same placeholder) |
| Set values and every measured value | **Tolerance values** and **battery voltages**, replaced by the word *hidden* |
| Red marking of failures, PASS / FAIL, time stamps | Batch numbers, stage codes, burn‑in dates, and on the shipping log: lot number, expiry and manufacturing dates |

> **About serial numbers.** On the real QC forms nobody types the serial number. The tester **interrogates** the pacemaker through the programming wand, reads the serial number stored inside the device, and prints it at the top of that device's column. So the record always belongs to the device that was actually on the jig. Here, that cell shows a placeholder.
>
> **About tolerances.** On the real forms a **Tolerance** column is printed next to every set value. The operator can compare each reading with its limit on the spot and see at a glance why a value turned red, and a QA auditor can check any result without opening the test program. The limits are product specifications, so this copy shows *hidden* instead of the numbers.
>
> **About battery voltages.** Battery readings are hidden too. A *hidden* cell that is **red** still marks a battery reading that failed.

---

## How a form is filled

```mermaid
flowchart TD
  A["A test run ends"] --> B{"Is there already a file for<br/>today · this model · this station?"}
  B -->|"no"| C["Create it from the QC form layout:<br/>company header, title, one row per check,<br/>set values and tolerances"]
  B -->|"yes"| D["Open it"]
  C --> E["Read the counter in cell A1<br/>→ the next free column"]
  D --> E
  E --> F["Write the serial number read from the device<br/>and every measured value"]
  F --> G["Values outside tolerance turn red<br/>Write the final PASS / FAIL"]
  G --> H["Save, update the counter,<br/>copy the file to the Backup folder"]
```

| Tester | One file per | File name | Example |
|---|---|---|---|
| Pacemaker Tester (QC1) | day × model × station | `DD-MM-YYYY_MODEL_Tn.xlsx` | `11-04-2026_8820_T1.xlsx` |
| Circuit Tester (QC2) | day × model × station | `DD-MM-YYYY_MODEL_Tn.xlsx` | `09-04-2026_297_T2.xlsx` |
| Burn‑in, master | the whole oven | `PACEMAKER_SERIAL_NUMBER.xlsx` | |
| Burn‑in, per device | one pacemaker, one column per day | `Jport-channel_MODEL_SERIAL.xlsx` | `J4-13_8820_SN-087.xlsx` (serial replaced) |
| Final Pacer Logger | one master log, one row per box | `PACER_LOG.xlsx` + a photo per box | `capture_20260410_104202.jpg` |

## How to read a form

| What you see | What it means |
|---|---|
| A **red** value | It is outside its tolerance: that check failed |
| **FAIL** in red on a result row | The device (or that test section) failed; the operator sees it without reading every number |
| Empty cells below a failure | Tests skipped on purpose: a gate or a safety stop ended the run (examples below) |
| The same `SN-` placeholder in two columns | The same device was tested again; both runs stay on the record |
| Shaded rows | Leakage checks (an output that should be off must read 0) and, on circuit forms, current‑draw rows |
| *hidden* in grey | A value removed for this public copy |
| The number in cell A1 | The tester's own counter: how many devices (or burn‑in days) are already on the form, so the next result goes into the next column |

---

## Pacemaker Tester (QC1): one form per model

The header comes first, then the model number and the row of serial numbers read from the devices. Below that is one row per check, in the order the tests run, ending with the final result. [How the tester works →](../systems/pacemaker-tester/)

### Pinnacle 8820 - Tester 1, 11 April 2026

![QC1 form, Pinnacle 8820](../images/reports/qc1-8820-pacemaker-t1.png)

- **15 runs** in one day on one station.
- **SN-11** (column N): the battery reading was out of range at the start and at the end (both red), so the result is **FAIL**. The tester skipped the pulse tests and went straight to the closing battery check and shipping mode.
- **SN-14** (column Q): several values were out of tolerance (amplitude after the magnet test, noise response, pulse shape, high‑amplitude pulse), and the device would not go back to shipping mode ("Failed to program OOO mode"). Result: **FAIL**. It was tested again in column R and passed.

[Download the Excel file](pacemaker-tester-qc1/11-04-2026_8820_T1.xlsx)

### Pinnacle-R 297 - Tester 2, 11 April 2026

![QC1 form, Pinnacle-R 297](../images/reports/qc1-297-pacemaker-t2.png)

- **10 runs.** Row 38 is the rate‑response test (the jig shakes the device for 30 seconds). Only the rate‑responsive model has this row.
- **SN-06** (column I): the battery reading was out of range, so the result is **FAIL** and the pulse tests were skipped.
- **SN-08** (columns K and L) was tested twice and passed both times.

[Download the Excel file](pacemaker-tester-qc1/11-04-2026_297_T2.xlsx)

### Charak 747R (MVP) - Tester 2, 11 April 2026

![QC1 form, Charak 747R MVP](../images/reports/qc1-747r-mvp-pacemaker-t2.png)

- **Dual chamber:** every check has an A (atrium) row and a V (ventricle) row, plus the AV‑delay rows.
- **SN-02** (column E): the ventricle pulse measured only 0.16 V. The **amplitude gate** stopped the run, so the rows below are empty and the result is **FAIL**. It was tested again in column F and passed.

[Download the Excel file](pacemaker-tester-qc1/11-04-2026_747R_MVP_T2.xlsx)

---

## Circuit Tester (QC2): one form per model

A circuit form is built from **test sections**. Each section ends with its own current‑draw row, a RESULT row and a time stamp. The number of sections follows the model: 11 for the 8820, 12 for the 297 (adds rate response) and 13 for the 747R MVP (adds AV delay). Every section ends in one of three ways: pass, fail but carry on, or **stop now**. [How the tester works →](../systems/circuit-tester/)

### Pinnacle-R 297 circuit - Tester 2, 9 April 2026

![First three test sections of the 297 circuit form](../images/reports/qc2-297-circuit-t2-top.png)

- **8 circuits**, each with a time stamp for every section.
- **SN-05** and **SN-06** (columns I, J): sensitivity was out of range, so Test 2 is **FAIL**. The run carried on and every other section passed.
- **SN-03** (column G): the unipolar impedance read 183 Ω on the 350 Ω load (Test 6) and the magnet amplitude was low (Test 8), so two sections are **FAIL**.
- **SN-08** (column L): there was no emergency ("urgent") pacing output (0.16 V, rate 0, current 0.08), so Test 3 is **FAIL** and the **safety stop** ended the run. The sections after it are empty.
- The battery section (Test 7) has its voltages hidden; the battery‑state rows (BOL / ERI / EOL) are shown.

<details>
<summary>Show the full form (147 rows)</summary>

![Full 297 circuit form](../images/reports/qc2-297-circuit-t2.png)

</details>

[Download the Excel file](circuit-tester-qc2/09-04-2026_297_T2.xlsx)

### Pinnacle 8820 circuit - Tester 1, 11 April 2026

- **4 circuits**, 11 test sections.
- **SN-04** (column H): unipolar sensitivity was out of range, so Test 2 is **FAIL**; all other sections passed.

<details>
<summary>Show the full form (139 rows)</summary>

![Full 8820 circuit form](../images/reports/qc2-8820-circuit-t1.png)

</details>

[Download the Excel file](circuit-tester-qc2/11-04-2026_8820_T1.xlsx)

### Charak 747R (MVP) circuit - Tester 2, 23 March 2026

- **7 circuits**, 13 test sections, each check on both the A and V channels.
- **SN-04** (column H): atrial sensitivity was out of range, so Test 2 is **FAIL**.
- **SN-01** (column E): the ventricle impedance read 1222 Ω on the 1 kΩ load, so Test 6 is **FAIL**.

<details>
<summary>Show the full form (218 rows)</summary>

![Full 747R MVP circuit form](../images/reports/qc2-747r-mvp-circuit-t2.png)

</details>

[Download the Excel file](circuit-tester-qc2/23-03-2026_747R_MVP_T2.xlsx)

---

## Burn-In System: one master sheet + one log per pacemaker

**How the files are made:** the operator types each pacemaker's port, channel, model and **serial number into the master sheet by hand**, once. When a burn‑in run starts, the tester takes **today's date** (the burn‑in start date, then one new column for every day) and uses it with the serial number to **create each device's own file** and fill it day by day. [How the burn‑in system works →](../systems/burn-in-system/)

### Master sheet

![Burn-in master sheet, port J1 and part of J2](../images/reports/burn-in-master-top.png)

- **One row per relay channel:** ports J1 – J4 with 32 channels each.
- A **dual‑chamber** pacemaker takes two rows (747A and 747V) with the same serial number (here, the same placeholder).
- **DNP** means no pacemaker is on that channel.
- **Burn‑in start date:** hidden in this copy.
- **Day 1 … Day 10:** one PASS / FAIL per day, with failures in red (J1‑27 and J1‑32 on day 1; J4‑13 from day 2, further down the sheet).

<details>
<summary>Show the whole sheet (all 4 ports)</summary>

![Full burn-in master sheet](../images/reports/burn-in-master.png)

</details>

[Download the Excel file](burn-in/PACEMAKER_SERIAL_NUMBER.xlsx)

### One log per pacemaker

The file name says where the device sits and what it is: `J4-13_8820_SN-087.xlsx` = port J4, channel 13, model 8820, then the serial number (replaced by its placeholder here). Every daily run adds the next column; the dates in the DATE row are hidden in these copies.

**Pinnacle 8820 (SN-087):** passed on day 1. From day 2 its sensitivity was out of range, so it is **FAIL** on days 2, 3 and 4. This kind of change over several days is what burn‑in exists to catch.

![Burn-in log, Pinnacle 8820](../images/reports/burn-in-j4-13-8820.png)

[Download the Excel file](burn-in/J4-13_8820_SN-087.xlsx)

**Pinnacle‑R 297 (SN-026):** on its first day the pulse amplitude measured 2.76 V against a 3.6 V setting, so the result is **FAIL**. The other checks were skipped (the amplitude gate).

![Burn-in log, Pinnacle-R 297](../images/reports/burn-in-j1-27-297.png)

[Download the Excel file](burn-in/J1-27_297_SN-026.xlsx)

**Charak 747 (SN-054, dual chamber):** the atrial channel (J2‑25) and the ventricular channel (J2‑26) share one file and the same day columns. It passed all 5 days. Sensitivity is shown as a bracket (e.g. 0.6 - 0.65): the device started sensing between those two test levels.

![Burn-in log, Charak 747](../images/reports/burn-in-j2-25-747.png)

[Download the Excel file](burn-in/J2-25_747_SN-054.xlsx)

---

## Final Pacer Logger: one row for every box

The last check before shipping. Each press of SPACE photographs the box label and reads the device inside through the wand, then writes **one row** to `PACER_LOG.xlsx`. [How the logger works →](../systems/final-pacer-logger/)

![Final Pacer Logger shipping log, 23 boxes](../images/reports/pacer-log.png)

- **23 boxes:** 10 dual chamber (747R, 747 PROMRI, mode DDD) and 13 single chamber (297, 297 PROMRI, 8820, mode VVI). Single‑chamber rows show **NA** in the atrium columns.
- **Column C, "Image name in CAPTURE LOG":** the label photo is saved in the `PACER CAPTURE LOG` folder under exactly this name, so every shipped box can be traced back to its picture (two examples below).
- **Serial in all three must match:** the serial from the **barcode** (column D), from the **label text** (column E, read by OCR) and from **interrogation** of the device (column K) must agree, or the box fails. The same placeholder in all three columns means they matched.
- **Shipping settings:** every setting read from the device (mode, amplitudes, pulse widths, sensitivities, polarities, rates, AV delays) must be the shipping value. A setting that is not turns **red**, and the **Results** column at the end of the row says **FAIL** in bold red.
- **Demo edits:** every real row in this extract passed. To show what a failure looks like, two rows were changed by hand. **Row 15** (dual chamber) has two failed settings: atrial pacing polarity and post‑pacing AV delay. **Row 24** (single chamber) has one: the rate. The downloaded file says this in a note under the table.
- **Hidden:** the format line, the three serial columns (placeholders), lot number, expiry date, manufacturing date and battery.

<table>
<tr>
<td width="50%"><img src="../images/pacer-logger/label-camera-view.jpg" alt="Label photo of a single-chamber box"></td>
<td width="50%"><img src="../images/pacer-logger/label-camera-view-dual.jpg" alt="Label photo of a dual-chamber box"></td>
</tr>
<tr>
<td><code>capture_20260410_104202.jpg</code> = row 21 (single chamber, 297)</td>
<td><code>capture_20260409_150005.jpg</code> = row 14 (dual chamber, 747R)</td>
</tr>
</table>

*Serial number, barcode, lot number, expiry and manufacturing dates are covered in the photos; the logger reads them.*

[Download the Excel file](final-pacer-logger/PACER_LOG.xlsx)

---

## Files in this folder

```
sample-reports/
  pacemaker-tester-qc1/
    11-04-2026_8820_T1.xlsx        Pinnacle 8820       · Tester 1
    11-04-2026_297_T2.xlsx         Pinnacle-R 297      · Tester 2
    11-04-2026_747R_MVP_T2.xlsx    Charak 747R (MVP)   · Tester 2
  circuit-tester-qc2/
    11-04-2026_8820_T1.xlsx        8820 circuit        · Tester 1
    09-04-2026_297_T2.xlsx         297 circuit         · Tester 2
    23-03-2026_747R_MVP_T2.xlsx    747R (MVP) circuit  · Tester 2
  burn-in/
    PACEMAKER_SERIAL_NUMBER.xlsx   master sheet, all 128 channels
    J4-13_8820_SN-087.xlsx         one 8820
    J1-27_297_SN-026.xlsx          one 297
    J2-25_747_SN-054.xlsx          one 747 (atrium + ventricle)
  final-pacer-logger/
    PACER_LOG.xlsx                 23 boxes, single + dual chamber
```

<sub>GitHub cannot preview Excel files: the images above are drawn from the cleaned files, and the download links give you the files themselves.</sub>
