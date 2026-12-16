# Autopsy Digital Forensics & Deleted Artifact Recovery (CIP-B102 Lab 01)

[![Course](https://img.shields.io/badge/Course-ICDFA%20CIP--B102-0f2942)](https://github.com) [![Toolset](https://img.shields.io/badge/Toolset-Autopsy%204.23.1-1e3a5f)](https://www.autopsy.com/) [![Platform](https://img.shields.io/badge/Platform-Windows%20%26%20PowerShell-2b6cb0)](https://learn.microsoft.com/powershell/)

**Examiner:** Joseph Agyapong\
**Case ID:** `CIP-B102-Lab1-JosephAgyapong`\
**Course:** ICDFA CIP-B102 — Foundations of Computer and Digital Forensics (Practical Lab 01)\
**Examination Date:** December 15, 2026

---

## Overview

This repository presents the formal forensic examination report and supporting case deliverables for **CIP-B102 Practical Lab 01**. Using **Autopsy 4.23.1** and **Windows PowerShell**, a read-only raw bit-stream disk image (`Ch01InChap01.dd`) was analyzed under strict chain-of-custody controls to recover deleted user documents, verify carved file duplicates, perform Solr-indexed keyword correlation, and export an evidentiary HTML report.

> **Scope & Preservation Note:** In accordance with lab guidelines, this examination used GUI-based Autopsy workflows rather than command-line Sleuth Kit utilities. The raw disk image (`Ch01InChap01.dd`) is excluded from this repository to maintain proper evidence handling practices.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `README.md` | Executive overview, chain-of-custody hashes, deleted-file summary, and keyword correlation findings |
| `CIP-B102-Lab1-Joseph-Agyapong.pdf` | Complete 9-page forensic examination report including methodology, evidence tables, limitations, and troubleshooting log |
| `CIP-B102-Lab1-Joseph-Agyapong.zip` | Archived case package containing exported artifacts (`outputs/`), Autopsy HTML report & hash logs (`reports/`), and step-by-step captures (`screenshots/`) |

---

## Evidence Register & Chain of Custody

Prior to ingestion into Autopsy, `Ch01InChap01.dd` was isolated in a dedicated `evidence` directory, verified via PowerShell `Get-FileHash`, and write-protected (`IsReadOnly: True`).

| Chain-of-Custody Attribute | Recorded Value |
| :--- | :--- |
| **Evidence Filename** | `Ch01InChap01.dd` |
| **Image Format & Size** | Raw bit-stream image (`1,474,560` bytes / `1,440 KB` / `1.40 MB`) |
| **Acquisition Timestamp** | December 14, 2026, 11:59:09 AM WAT |
| **Examination Window** | December 15, 2026, 21:33–22:22 GMT (`GMT+0:00` normalization) |
| **Write-Protection Status** | `IsReadOnly: True` (verified via PowerShell `Get-Item`) |
| **MD5 Digest** | `A117773BCF1FC88EC0AB8E0A349FBBC8` |
| **SHA-256 Digest** | `3CE8053E4F3D9C8AB98B3AADB2480685EFBBE4980D34297B83BD5A09B1A7B122` |

---

## Key Forensic Findings

### 1. Deleted File Recovery & Carved Duplicate Verification

Inspection of `Deleted Files` identified **4 deleted file-system entries** clustered on **December 9, 2005 (06:50:28–06:59:09 GMT)** alongside carved items under `/$CarvedFiles/1/`:

| File Path in Image | Status | Size | MD5 Hash | Investigative Notes |
| :--- | :--- | :--- | :--- | :--- |
| `/Billing Letter.doc` | Deleted (Unallocated) | `24,064` B | `9fe241d0dde27e83442010b3eee5ad32` | Tagged & exported; letter dated Oct 13, 2005 to Laura Roper (`$500` fee for `www.lauras_stuff.com`) |
| `/Regrets.doc` | Deleted (Unallocated) | `23,552` B | `ebcf8f22bdf81af6f6a16709d30c1dad` | Tagged & exported; domain unavailability notice signed by George Montgomery |
| `/confirmation.txt` | Deleted (Unallocated) | `227` B | `18e391549e4a8bc990b254f580b53bb0` | Domain registration confirmation referencing `ftp.acmeserver.com` |
| `/letter1.txt` | Deleted (Unallocated) | `121` B | `40f88104f690a0914ac015e898315123` | Plain-text correspondence regarding an August 18 meeting |
| `/$CarvedFiles/1/f0000000_13_October_2003.doc` | Carved | `24,064` B | `9fe241d0dde27e83442010b3eee5ad32` | Hash-verified duplicate of `Billing Letter.doc` (`0000-00-00` FS timestamps) |
| `/$CarvedFiles/1/f0000049_02_November_2003.doc` | Carved | `23,552` B | `ebcf8f22bdf81af6f6a16709d30c1dad` | Hash-verified duplicate of `Regrets.doc` (`0000-00-00` FS timestamps) |

### 2. Targeted Keyword Search & Cross-Artifact Correlation

Solr-indexed keyword searches connected entities across active databases (`Client info.mdb`), spreadsheets (`Income.xls`), deleted files, carved documents, and unallocated space (`$Unalloc`):

* **`Watson` (6 hits):** Linked **Randall Watson** (89 Darnell Street, Des Moines, WA 98000) across `Client info.mdb`, `Income.xls` (`$575.00`, `$175.00`, `$150.00`, `$900.00`), `Regrets.doc`, carved copies, and unallocated blocks.
* **`laura` (7 hits):** Linked **Laura Roper** (48 Mockingbird Lane, Des Moines, WA 98000) across `Client info.mdb`, `Billing Letter.doc`, `confirmation.txt`, `Income.xls` (`$450.00`, `$75.00`, `$150.00`, `$675.00`), carved copies, and `$Unalloc`.
* **`George` (11 hits):** Correlated **George Montgomery** (`george.montgomery@nowhere.com`, `(206) 555-1212`) in `Regrets.doc` and **Thomas George** (`www.lauras_stuff.com`, IP `123.13.78.231`, InterNIC) in `Client info.mdb` and `Income.xls` (`$450.00`, `$120.00`, `$150.00`, `$720.00` toward a `$3,945.00` total).

---

## Tools & Ingest Configuration

* **Forensic Suite:** Autopsy `4.23.1` (Time Zone: `GMT+0:00`, Orphan FAT file recovery enabled, File Type Identification & Solr Keyword Search ingest modules)
* **Host Utilities:** Windows PowerShell (`Get-FileHash` for MD5/SHA-256 verification, `Get-Item` for read-only attribute enforcement)
