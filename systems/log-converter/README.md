# Device Log Converter

[← Back to overview](../../README.md)

**In one sentence:** a batch tool that takes ZIP archives of pacemaker log files exactly as they arrive (ZIPs inside ZIPs), unpacks everything, converts each device log to Excel with an existing log‑reader program, and merges the results into one master workbook.

| | |
|---|---|
| **Status** | In use |
| **Built with** | Python · 7‑Zip command line · an external log‑reader program · openpyxl |
| **Size** | ~150 lines of Python |

---

## Why it was needed

Device logs arrive as archives that contain more archives, each holding dozens of `.iex` log files. Converting them meant unzipping by hand, opening every file in a converter one by one, and copying the results into a spreadsheet.

## How it works

```mermaid
flowchart LR
  IN["Input folder:<br/>archives as received"] --> U["Unzip, then keep unzipping<br/>until no ZIP is left"]
  U --> F["Find every .iex device log<br/>(files with certain name suffixes skipped)"]
  F --> C["Convert each log to Excel<br/>with the external reader<br/>(skip ones already converted)"]
  C --> O["Output folder mirrors<br/>the archive's own folder tree"]
  O --> M[("MASTER_LOG.xlsx<br/>all rows in one sheet")]
```

- **Folder names are cleaned** (spaces replaced) because the older converter program cannot handle spaces in paths.
- **Safe to run again:** logs that were already converted are skipped, and temporary folders are removed after each archive.
- **Per‑archive error handling:** one broken archive or log is reported and skipped without stopping the batch.

## Demo run

This is the real script, run on a made‑up batch: two archives with ZIPs inside ZIPs (one three levels deep), holding eight placeholder `.iex` logs. Only the folder paths in the script were changed for the demo. The external log‑reader program is not part of this portfolio, so a small stand‑in takes its place and writes one placeholder row per log.

![Console output of a demo run of the log converter](../../images/log-converter/console-run.png)
*What the console shows: each archive is unpacked and every log is converted, except `SN-003_A.iex`, which is skipped by its name rule. The OUTPUT folder copies the archives' own folder structure, with spaces turned into underscores.*

![MASTER_LOG.xlsx after the demo run](../../images/log-converter/master-log.png)
*`MASTER_LOG.xlsx` after the run: one row per converted log, added under the existing header. The columns come from the stand‑in, not from the real reader.* [Download the demo file](../../sample-reports/log-converter/MASTER_LOG.xlsx)

## Code structure

| Function | Job |
|---|---|
| Extract archive | Unpacks one archive into a clean working folder with 7‑Zip |
| Nested unzip loop | Repeats until no ZIP files remain inside |
| Convert one log | Runs the external reader on one `.iex` file and moves its Excel output into place |
| Merge into master | Appends every converted workbook to `MASTER_LOG.xlsx` |
