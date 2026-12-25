# PEfetch

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=40&duration=2400&pause=1600&color=FFFFFF&center=true&vCenter=true&width=600&height=70&lines=HEXAC;PEFETCH">
  <img alt="HEXAC PEfetch" src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=40&duration=2400&pause=1600&color=111111&center=true&vCenter=true&width=600&height=70&lines=HEXAC;PEFETCH">
</picture>

A Windows Prefetch artifact analyzer for examining program execution history and recorded file activity.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-111111?style=flat-square)
![Architecture](https://img.shields.io/badge/arch-x64-111111?style=flat-square)
![Version](https://img.shields.io/badge/version-1.0.0-111111?style=flat-square)
![Access](https://img.shields.io/badge/access-read--only-111111?style=flat-square)
![Network](https://img.shields.io/badge/network-offline-111111?style=flat-square)
![License](https://img.shields.io/badge/pricing-free-111111?style=flat-square)

<br>

https://github.com/user-attachments/assets/5a14a39d-135a-4f9d-b2b4-dd0dd7619910

</div>

## Overview

PEfetch is an offline Windows forensic utility for analyzing Windows Prefetch (`.pf`) artifacts.

It extracts execution metadata, timestamps, run counts, and recorded file references, presenting them in a structured interface with traceable evidence.

PEfetch reads existing Prefetch records without modifying the original files.

## Features

- Execution history with program names, run counts, and stored timestamps
- File and folder reference analysis with classification and search filters
- Chronological UTC timeline with event categorization
- Record inspection with decoded values and exact file offsets
- Transparent heuristic analysis with severity and confidence indicators
- HTML, JSON, and CSV report export
- Support for compressed and uncompressed Prefetch files
- Compatibility with Prefetch formats from Windows XP through Windows 11
- Fully offline operation with no telemetry or network connections

## Analysis

PEfetch separates recorded evidence from heuristic interpretation.

Each finding provides:

- Supporting evidence and source locations
- Explanation of the observed pattern
- Confidence and severity indicators
- Potential benign explanations and limitations
- Suggested follow-up investigation steps

Findings are investigative leads, not definitive conclusions.

## Requirements

| Component | Requirement |
| --- | --- |
| OS | Windows 10 or Windows 11, x64 |
| Runtime | [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) |
| Privileges | Administrator recommended |
| Input | Windows Prefetch `.pf` files |
| Network | Not required |

## Getting Started

1. Run `PEfetch.exe`.
2. Open the **Scan Prefetch** screen.
3. Select a source using one of the available methods:
   - **Choose folder** — select a Prefetch directory.
   - **Choose .pf files** — select individual artifacts.
   - **Drag and drop** — drop folders or `.pf` files onto the interface.
4. Confirm the selected source and click **Start scan**.
5. Review the results through the Dashboard, Execution History, File References, or Anomaly Detection pages.
6. Export reports when needed.

Invalid Prefetch files are reported with an explanation. Their presence does not interrupt the remaining scan.

## Reports

| Format | Description |
| --- | --- |
| HTML | Self-contained, script-free report for viewing, printing, and archiving |
| JSON | Structured evidence and heuristic findings |
| CSV | Timeline, file-reference, and finding tables |

Reports are generated locally and saved to the destination selected by the user.

## Forensic Notes

- Modern Windows versions retain up to eight execution timestamps per Prefetch entry.
- Run counts may exceed the number of retained timestamps.
- Timeline entries represent retained records, not a complete execution history.
- Recorded file references do not establish whether a file currently exists.
- Timestamps are displayed in UTC without timezone conversion.
- Heuristic scores are prioritization signals, not probabilities of malicious activity.
- A missing finding does not establish that no activity occurred.
- Findings should be corroborated using other artifacts such as Amcache, UserAssist, SRUM, and Windows event logs.

PEfetch is not an antivirus, anti-cheat, or compliance scanner.

## Privacy & Security

- No internet connection required.
- No telemetry, analytics, or account system.
- No cloud processing or external services.
- Original Prefetch files are opened for reading only.
- No original evidence is renamed, rewritten, or deleted.
- Parsing, analysis, and report generation happen locally.

## Download

Download the latest `PEfetch.exe` from the **[Releases](https://github.com/katexd1337/pefetch/releases)** page.

> PEfetch is not code-signed. Windows SmartScreen may display a warning when launching the executable for the first time. Only run software obtained from a source you trust.

## Developer

Developed by **HEXAC**.

Third-party component notices are available in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
