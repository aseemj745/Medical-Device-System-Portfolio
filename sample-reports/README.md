# Sample Reports: what the testers write

[← Back to overview](../README.md)

**In one sentence:** every tester writes its results straight into Excel. These samples use the exact layouts the testers produce: a QC form for each pacemaker type on each tester, the burn‑in logs, and the Final Pacer Logger's shipping log. You see what the operator and the QA auditor see.

> **All data on this page is placeholder data.** The files keep the production layout, the test order, the colour coding and the PASS / FAIL logic. Everything else has been anonymized and changed: every set value, every measured value, serial numbers, model names, times, dates and photo names. Tolerances and battery voltages are hidden. **This is not real test data.**

Every file can be downloaded, and every one has a picture so you can see it without opening Excel.

| Kept from the production format | Changed or hidden in these samples |
|---|---|
| Form layout: header block, title, one row per check, a set‑value and a tolerance column, one column per device | Company name and address, replaced by a generic header; the format‑number / revision line removed |
| Test order, test sections, RESULT rows and time‑stamp rows | **Every set value and every measured value**, replaced by placeholder numbers |
| How a failure is shown: red values, FAIL rows, and the empty cells left when a gate or safety stop ends a run | **Model names**, replaced by pacemaker types: single chamber (SC), single chamber rate‑responsive (SCR), dual chamber MVP (DC) |
| | **Serial numbers** (`SN-01` …; the same device keeps the same placeholder), times, dates, lot numbers and photo names |
| | **Tolerances** and **battery voltages**, shown as *hidden* |

> **About serial numbers.** On the real QC forms nobody types the serial number. The tester **interrogates** the pacemaker through the programming wand, reads the serial number stored inside the device, and prints it at the top of that device's column. So the record always belongs to the device that was actually on the jig. Here, that cell shows a placeholder.
>
> **About tolerances.** On the real forms a **Tolerance** column is printed next to every set value. The operator can compare each reading with its limit on the spot and see at a glance why a value turned red, and a QA auditor can check any result without opening the test program. The limits are product specifications, so these samples show *hidden* instead of the numbers.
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

| Tester | One file per | File name in production | Sample file here |
|---|---|---|---|
| Pacemaker Tester (QC1) | day × model × station | `DD-MM-YYYY_MODEL_Tn.xlsx` | `QC1_single-chamber_T1.xlsx` |
| Circuit Tester (QC2) | day × model × station | `DD-MM-YYYY_MODEL_Tn.xlsx` | `QC2_single-chamber-circuit_T1.xlsx` |
| Burn‑in, master | the whole oven | `PACEMAKER_SERIAL_NUMBER.xlsx` | `PACEMAKER_SERIAL_NUMBER.xlsx` |
| Burn‑in, per device | one pacemaker, one column per day | `Jport-channel_MODEL_SERIAL.xlsx` | `J4-13_SC_SN-087.xlsx` |
| Final Pacer Logger | one master log, one row per box | `PACER_LOG.xlsx` + a time‑stamped photo per box | `PACER_LOG.xlsx`, photos `capture_01.jpg` … |

The sample files are renamed: no dates, and a pacemaker type instead of the model number.

## How to read a form

| What you see | What it means |
|---|---|
| A **red** value | It is outside its tolerance: that check failed |
| **FAIL** in red on a result row | The device (or that test section) failed; the operator sees it without reading every number |
| Empty cells below a failure | Tests skipped on purpose: a gate or a safety stop ended the run (examples below) |
| The same `SN-` placeholder in two columns | The same device was tested again; both runs stay on the record |
| Shaded rows | Leakage checks (an output that should be off must read 0) and, on circuit forms, current‑draw rows |
| *hidden* in grey | A value removed from these samples |
| The number in cell A1 | The tester's own counter: how many devices (or burn‑in days) are already on the form, so the next result goes into the next column |

---

## Pacemaker Tester (QC1): one form per pacemaker type

The header comes first, then the pacemaker type and the row of serial numbers read from the devices. Below that is one row per check, in the order the tests run, ending with the final result. [How the tester works →](../systems/pacemaker-tester/)

### Single chamber - Tester 1

![QC1 form, single chamber](../images/reports/qc1-single-chamber-t1.png)

- **15 runs** on one station.
- **SN-11** (column N): the battery reading was out of range at the start and at the end (both red), so the result is **FAIL**. The tester skipped the pulse tests and went straight to the closing battery check and shipping mode.
- **SN-14** (column Q): several values were out of tolerance (amplitude after the magnet test, noise response, pulse shape, high‑amplitude pulse), and the device would not go back to shipping mode ("Failed to program OOO mode"). Result: **FAIL**. It was tested again in column R and passed.

[Download the Excel file](pacemaker-tester-qc1/QC1_single-chamber_T1.xlsx)

### Single chamber rate‑responsive - Tester 2

![QC1 form, single chamber rate-responsive](../images/reports/qc1-single-chamber-rr-t2.png)

- **10 runs.** Row 38 is the rate‑response test (the jig shakes the device for 30 seconds). Only the rate‑responsive type has this row.
- **SN-06** (column I): the battery reading was out of range, so the result is **FAIL** and the pulse tests were skipped.
- **SN-08** (columns K and L) was tested twice and passed both times.

[Download the Excel file](pacemaker-tester-qc1/QC1_single-chamber-rate-responsive_T2.xlsx)

### Dual chamber MVP - Tester 2

![QC1 form, dual chamber MVP](../images/reports/qc1-dual-chamber-mvp-t2.png)

- **Dual chamber:** every check has an A (atrium) row and a V (ventricle) row, plus the AV‑delay rows.
- **SN-02** (column E): the ventricle pulse measured only 0.19 V. The **amplitude gate** stopped the run, so the rows below are empty and the result is **FAIL**. It was tested again in column F and passed.

[Download the Excel file](pacemaker-tester-qc1/QC1_dual-chamber-MVP_T2.xlsx)

---

## Circuit Tester (QC2): one form per pacemaker type

A circuit form is built from **test sections**. Each section ends with its own current‑draw row, a RESULT row and a time stamp. The number of sections follows the pacemaker type: 11 for single chamber, 12 for single chamber rate‑responsive (adds rate response) and 13 for dual chamber MVP (adds AV delay). Every section ends in one of three ways: pass, fail but carry on, or **stop now**. [How the tester works →](../systems/circuit-tester/)

### Single chamber rate‑responsive circuit - Tester 2

![First three test sections of the single chamber rate-responsive circuit form](../images/reports/qc2-single-chamber-rr-circuit-t2-top.png)

- **8 circuits**, each with a time stamp for every section.
- **SN-05** and **SN-06** (columns I, J): sensitivity was out of range, so Test 2 is **FAIL**. The run carried on and every other section passed.
- **SN-03** (column G): the unipolar impedance read 220 Ω on the 420 Ω load (Test 6) and the magnet amplitude was low (Test 8), so two sections are **FAIL**.
- **SN-08** (column L): there was no emergency ("urgent") pacing output (0.19 V, rate 0, current 0.07), so Test 3 is **FAIL** and the **safety stop** ended the run. The sections after it are empty.
- The battery section (Test 7) has its voltages hidden; the battery‑state rows (BOL / ERI / EOL) are shown.

<details>
<summary>Show the full form</summary>

![Full single chamber rate-responsive circuit form](../images/reports/qc2-single-chamber-rr-circuit-t2.png)

</details>

[Download the Excel file](circuit-tester-qc2/QC2_single-chamber-rate-responsive-circuit_T2.xlsx)

### Single chamber circuit - Tester 1

- **4 circuits**, 11 test sections.
- **SN-04** (column H): unipolar sensitivity was out of range, so Test 2 is **FAIL**; all other sections passed.

<details>
<summary>Show the full form</summary>

![Full single chamber circuit form](../images/reports/qc2-single-chamber-circuit-t1.png)

</details>

[Download the Excel file](circuit-tester-qc2/QC2_single-chamber-circuit_T1.xlsx)

### Dual chamber MVP circuit - Tester 2

- **7 circuits**, 13 test sections, each check on both the A and V channels.
- **SN-04** (column H): atrial sensitivity was out of range, so Test 2 is **FAIL**.
- **SN-01** (column E): the ventricle impedance read 1455 Ω on the 1200 Ω load, so Test 6 is **FAIL**.

<details>
<summary>Show the full form</summary>

![Full dual chamber MVP circuit form](../images/reports/qc2-dual-chamber-mvp-circuit-t2.png)

</details>

[Download the Excel file](circuit-tester-qc2/QC2_dual-chamber-MVP-circuit_T2.xlsx)

---

## Burn-In System: one master sheet + one log per pacemaker

**How the files are made:** the operator types each pacemaker's port, channel, model and **serial number into the master sheet by hand**, once. When a burn‑in run starts, the tester takes **today's date** (the burn‑in start date, then one new column for every day) and uses it with the serial number to **create each device's own file** and fill it day by day. [How the burn‑in system works →](../systems/burn-in-system/)

### Master sheet

![Burn-in master sheet, port J1 and part of J2](../images/reports/burn-in-master-top.png)

- **One row per relay channel:** ports J1 – J4 with 32 channels each.
- A **dual‑chamber** pacemaker takes two rows (DC-A and DC-V) with the same serial number (here, the same placeholder).
- **DNP** means no pacemaker is on that channel.
- **Burn‑in start date:** hidden.
- **Day 1 … Day 10:** one PASS / FAIL per day, with failures in red (J1‑27 and J1‑32 on day 1; J4‑13 from day 2, further down the sheet).

<details>
<summary>Show the whole sheet (all 4 ports)</summary>

![Full burn-in master sheet](../images/reports/burn-in-master.png)

</details>

[Download the Excel file](burn-in/PACEMAKER_SERIAL_NUMBER.xlsx)

### One log per pacemaker

The file name says where the device sits and what it is: `J4-13_SC_SN-087.xlsx` = port J4, channel 13, single chamber, then the serial number placeholder. Every daily run adds the next column; the dates in the DATE row are hidden.

**Single chamber (SN-087):** passed on day 1. From day 2 its sensitivity was out of range, so it is **FAIL** on days 2, 3 and 4. This kind of change over several days is what burn‑in exists to catch.

![Burn-in log, single chamber](../images/reports/burn-in-j4-13-sc.png)

[Download the Excel file](burn-in/J4-13_SC_SN-087.xlsx)

**Single chamber rate‑responsive (SN-026):** on its first day the pulse amplitude measured 3.84 V against a 5.0 V setting, so the result is **FAIL**. The other checks were skipped (the amplitude gate).

![Burn-in log, single chamber rate-responsive](../images/reports/burn-in-j1-27-scr.png)

[Download the Excel file](burn-in/J1-27_SCR_SN-026.xlsx)

**Dual chamber (SN-054):** the atrial channel (J2‑25) and the ventricular channel (J2‑26) share one file and the same day columns. It passed all 5 days. Sensitivity is shown as a bracket (e.g. 0.5 - 0.54): the device started sensing between those two test levels.

![Burn-in log, dual chamber](../images/reports/burn-in-j2-25-dc.png)

[Download the Excel file](burn-in/J2-25_DC_SN-054.xlsx)

---

## Final Pacer Logger: one row for every box

The last check before shipping. Each press of SPACE photographs the box label and reads the device inside through the wand, then writes **one row** to `PACER_LOG.xlsx`. [How the logger works →](../systems/final-pacer-logger/)

![Final Pacer Logger shipping log, 23 boxes](../images/reports/pacer-log.png)

- **23 boxes:** 10 dual chamber (DC, mode DDD) and 13 single chamber (SCR and SC, mode VVI). Single‑chamber rows show **NA** in the atrium columns.
- **Column C, "Image name in CAPTURE LOG":** the label photo is saved in the `PACER CAPTURE LOG` folder under exactly this name, so every shipped box can be traced back to its picture (two examples below). In production the names are time‑stamped; here they are placeholders.
- **Serial in all three must match:** the serial from the **barcode** (column D), from the **label text** (column E, read by OCR) and from **interrogation** of the device (column K) must agree, or the box fails. The same placeholder in all three columns means they matched.
- **Shipping settings:** every setting read from the device (mode, amplitudes, pulse widths, sensitivities, polarities, rates, AV delays) must be the shipping value. A setting that is not turns **red**, and the **Results** column at the end of the row says **FAIL** in bold red. The numbers here are placeholders.
- **Failure examples:** **row 15** (dual chamber) has two failed settings: atrial pacing polarity and post‑pacing AV delay. **Row 24** (single chamber) has one: the rate.
- **Hidden:** the format line, date, lot number, expiry date, manufacturing date and battery. Serial numbers, times and photo names are placeholders.

<table>
<tr>
<td width="50%"><img src="../images/pacer-logger/label-camera-view.jpg" alt="Label photo of a single-chamber box"></td>
<td width="50%"><img src="../images/pacer-logger/label-camera-view-dual.jpg" alt="Label photo of a dual-chamber box"></td>
</tr>
<tr>
<td><code>capture_15.jpg</code> = row 21 (single chamber rate‑responsive)</td>
<td><code>capture_08.jpg</code> = row 14 (dual chamber)</td>
</tr>
</table>

*Serial number, barcode, lot number, expiry and manufacturing dates, product name and model are covered in the photos; the logger reads them.*

[Download the Excel file](final-pacer-logger/PACER_LOG.xlsx)

---

## Battery Tester: one file per lot (demo)

The [battery tester](../systems/battery-tester/) writes one Excel file per lot, with a column pair for every stage (PRE1, POST1, …). This file comes from a demo run with a simulated battery board: 16 batteries, with POST1 taken 3 h 12 min after PRE1 (the batteries stay on the 100 kΩ load for at least 3 hours). A voltage outside the pass window is shown in red, here battery 4 after the load period. All voltages, including the nominal voltage in the title, are placeholders.

![Battery log from the demo run](../images/battery-tester/battery-log.png)

[Download the Excel file](battery-tester/Battery_Measurements_HCB_LOT-01.xlsx)

---

## Device Log Converter: merged master workbook (demo)

The [log converter](../systems/log-converter/) unpacks archived device logs, converts each log to Excel and merges them into `MASTER_LOG.xlsx`. This file comes from a demo run on placeholder logs. The program that converts each log is not part of this portfolio, so a stand‑in replaced it, and the columns are placeholders.

![MASTER_LOG.xlsx from the demo run](../images/log-converter/master-log.png)

[Download the Excel file](log-converter/MASTER_LOG.xlsx)

---

## Files in this folder

```
sample-reports/
  pacemaker-tester-qc1/
    QC1_single-chamber_T1.xlsx                           single chamber              · Tester 1
    QC1_single-chamber-rate-responsive_T2.xlsx           single chamber rate-resp.   · Tester 2
    QC1_dual-chamber-MVP_T2.xlsx                         dual chamber MVP            · Tester 2
  circuit-tester-qc2/
    QC2_single-chamber-circuit_T1.xlsx                   single chamber circuit      · Tester 1
    QC2_single-chamber-rate-responsive-circuit_T2.xlsx   single chamber rate-resp.   · Tester 2
    QC2_dual-chamber-MVP-circuit_T2.xlsx                 dual chamber MVP circuit    · Tester 2
  burn-in/
    PACEMAKER_SERIAL_NUMBER.xlsx                         master sheet, all 128 channels
    J4-13_SC_SN-087.xlsx                                 one single chamber
    J1-27_SCR_SN-026.xlsx                                one single chamber rate-responsive
    J2-25_DC_SN-054.xlsx                                 one dual chamber (atrium + ventricle)
  final-pacer-logger/
    PACER_LOG.xlsx                                       23 boxes, single + dual chamber
  battery-tester/
    Battery_Measurements_HCB_LOT-01.xlsx                 demo lot, PRE1 + POST1, 16 batteries
  log-converter/
    MASTER_LOG.xlsx                                      demo run, 8 placeholder logs merged
```

<sub>GitHub cannot preview Excel files: the images above are drawn from the sample files, and the download links give you the files themselves. All values are placeholders.</sub>
