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

## Code structure

| Function | Job |
|---|---|
| Extract archive | Unpacks one archive into a clean working folder with 7‑Zip |
| Nested unzip loop | Repeats until no ZIP files remain inside |
| Convert one log | Runs the external reader on one `.iex` file and moves its Excel output into place |
| Merge into master | Appends every converted workbook to `MASTER_LOG.xlsx` |
