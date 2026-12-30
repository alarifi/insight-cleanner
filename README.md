<div align="center">
  <img src="./docs/assets/insight-cleaner-github-banner.png" alt="INSIGHT Cleaner Banner" width="100%" />
  <h1>INSIGHT Cleaner (v1.0.0)</h1>
  <p><strong>Lightweight Windows Temporary File & Cache Maintenance Utility</strong></p>
  <p>
    <a href="./README.ar.md">العربية</a> ·
    Official Product Page ·
    GitHub Releases
  </p>
</div>

---

## Overview & Problem Solved
Reclaims disk space consumed by accumulated Windows temp folders, browser caches, and system logs without risking user documents.

- **Version & Status:** `v1.0.0` — **Stable** (Released `2026-10-27`)

## Key Features
- Targeted Windows Temp, Prefetch, and browser cache cleanup (v1.0.0).
- Category selection before running cleanup.
- Recycle/safe exclusion boundaries preserving user Documents/Desktop.
- Available in both Setup Installer and Portable ZIP.

## Practical Use Cases
- Clearing temporary caches before backups.
- Freeing space on small SSD system drives.

## Interface Screenshots
- Official UI screenshots will be synced to `docs/screenshots/` upon repository rollout.

## Direct Downloads & Integrity Verification
| Edition | Download Link | File Size | SHA-256 Checksum |
|---|---|---|---|
| **Setup Installer** | InsightCleaner_Setup_v1.0.0.exe | 4.60 MB (4,819,587 bytes) | `7a81e4ad968125072a8bb888db4a7bd9b51fbd313db1e074c05f5598f170d6fb` |
| **Portable ZIP** | InsightCleaner_Portable_v1.0.0.zip | 3.24 MB (3,394,043 bytes) | `de8e8647fffa9e29209f2dc9d780b5797ae238869e023515689aa329c00cd5c3` |

> **Note:** SHA-256 verifies file integrity against corruption or tampering; it is **not** an Authenticode digital signature. Executables are currently unsigned.

## System Requirements
Windows 10 / Windows 11 (64-bit) · .NET Desktop Runtime (x64) · 512 MB RAM.

## Installation
1. Download Setup or Portable ZIP.
2. Verify SHA-256.
3. Run installer or extract portable archive.

## Quick Usage Guide
1. Run Scan to preview removable cache categories.
2. Uncheck any category you wish to keep.
3. Click Clean to remove selected temporary files.

## Known Limitations & Warnings
Repository slug remains `insight-cleanner` for link compatibility. Permanently deleted temp files cannot be restored unless backed up. Executables are unsigned.

## Frequently Asked Questions
**Q: Can cleaned files be restored?**
Permanent cache deletions cannot be undone; verify selections first.


## License & Privacy
- **License:** Freeware for personal and internal business use.
- **Privacy:** Operates locally without uploading file lists.

## Support & Official Website
- **Official Website:** 
- **Issue Tracker:** GitHub Issues

---

<div align="center"><strong>If you find this project useful, please consider starring this repository and sharing your feedback!</strong></div>
