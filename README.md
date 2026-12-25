# PEfetch

**PEfetch** is an offline Windows application that turns Windows Prefetch (`.pf`) records into clear, traceable evidence: what ran, when it ran, and which files and folders it accessed.

It is designed for anyone who wants to understand activity on a Windows system — from users checking their own PC to digital forensics and incident response professionals reviewing evidence. PEfetch reads only what is already recorded in Prefetch files. It never modifies, deletes, or uploads anything.

- Version: `1.0.0`
- Developer: **HEXAC**
- Platform: Windows 10 / 11 (64-bit)
- Pricing: Free

---

## Why PEfetch

Windows keeps a record of recently executed programs in Prefetch files. Those records answer practical questions: Which programs ran? When? How often? What did they touch? PEfetch makes those records readable and connects every observation back to where it came from in the file, so you can review the evidence yourself instead of relying on a black box.

---

## What You Can Do

- **Review execution history** — see which programs ran, their run counts, and their stored execution timestamps.
- **Inspect file and folder references** — view the paths and directories recorded for each program, with classification and search filters.
- **Follow a UTC timeline** — examine recorded events in chronological order, separated by type.
- **Trace every detail** — open any record to see its decoded value and exact location in the Prefetch file.
- **Review notable observations** — PEfetch runs a transparent heuristic rule engine and presents findings with context, not verdicts.
- **Export reports** — save a self-contained HTML report, structured JSON, or CSV tables for further review.
- **Work entirely offline** — no network connections, no telemetry, no accounts.

PEfetch reads Prefetch files from Windows XP through Windows 11 and handles both compressed and uncompressed files.

---

## Download

Download the latest `PEfetch.exe` from the **Releases** page.

Requirements:

- Windows 10 or Windows 11 (64-bit)
- Microsoft Edge WebView2 Runtime (normally already installed on Windows 10/11)
- Administrator permission is requested so the default `C:\Windows\Prefetch` folder can be read

PEfetch is not code-signed, so Microsoft Defender SmartScreen may show a warning on first launch. Choose **More info → Run anyway** if you downloaded the file from this repository.

---

## Getting Started

1. Run `PEfetch.exe`.
2. On the **Scan Prefetch** screen:
   - **Choose folder** to select a folder such as `C:\Windows\Prefetch`,
   - **Choose .pf files** to pick individual files, or
   - drag and drop a folder or `.pf` files onto the page.
3. Confirm the source and select **Start scan**.
4. When the scan finishes, open the **Dashboard**, **Execution History**, **File References**, or **Anomaly Detection** pages.
5. Export a report from the Dashboard or from the relevant analysis page.

Only Prefetch files are read. If a file is not a valid `.pf` file, it is listed with a reason and the rest of the scan continues.

---

## Reading Findings

PEfetch separates **recorded facts** from **heuristic inference**.

Every finding shows:

- the evidence it is based on, with file locations where applicable
- meaning — what the pattern may indicate
- confidence and severity, as prioritization signals
- benign explanations and limitations
- suggested next checks

Important:

- Findings are investigative leads, not conclusions.
- Severity, confidence, and score are not probabilities of malicious behavior.
- A program name or path alone never proves intent.
- The absence of a finding does not mean the absence of activity.
- PEfetch is not an antivirus, anti-cheat, or compliance scanner.

Always corroborate a finding with other evidence before drawing conclusions.

---

## Reports

| Format | Best for |
| --- | --- |
| HTML | A self-contained, script-free report for reading, printing, or archiving |
| JSON | Structured facts and inference for further processing |
| CSV | Timeline, file-reference, and finding tables for spreadsheets or other tools |

Reports are saved only to the location you confirm in the save dialog. Exports include paths and file names recorded in the evidence; handle them as carefully as the evidence itself.

---

## Privacy and Offline Operation

- PEfetch does not connect to the internet.
- No telemetry, analytics, accounts, or update checks.
- No cloud services are required.
- Evidence files are opened for reading only; originals are never renamed, rewritten, or deleted.
- All parsing, analysis, and report generation happen locally on your machine.

---

## Limitations

- On modern Windows, Prefetch keeps up to eight execution timestamps per program. The recorded run count can be much higher than the number of timeline entries.
- Timeline entries show retained timestamps, not a complete execution history.
- File references show paths recorded inside Prefetch artifacts; they do not prove that a file currently exists on disk.
- Timestamps are displayed in UTC exactly as recorded, without timezone conversion. The recorded write precision depends on the system timer.
- Heuristic findings depend on recorded paths, timestamps, and counters and should be checked against other artifacts (for example Amcache, UserAssist, SRUM, or event logs).
- Nonstandard volume blocks may produce warnings instead of decoded values.

---

## Developer

PEfetch is developed by **HEXAC**.

Third-party component notices are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
