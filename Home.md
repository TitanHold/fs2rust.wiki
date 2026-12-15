# `fs2rust` Project Wiki

> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** This project is under active pre-release development; APIs, CLI flags, schemas, and packaging may change without notice.

Welcome to the official documentation hub for **`fs2rust` (`v0.1.0`)** — a **24-tool pure-Rust filesystem search, hashing & shortcut suite (`search`), NTFS/ADS/USN/SMART & ETW storage telemetry suite (`ntfs`), and structured CSV/diff/GuapQuery/EXIF/HTML/vCard data suite (`data`)**, exposing **32 policy-gated MCP endpoints (`24` read-only + `8` mutating actions)** alongside Dual Native GUIs (`fs2rust-win32` & `fs2rust-iced`).

- **Repository:** <https://github.com/TitanHold/fs2rust>
- **Ecosystem Hub:** <https://guap.ca/fs2rust/>
- **Current Version:** `0.1.0` (`Rust 2024 Edition`, 9 crates, integrated with `guap-kit`)
- **License:** Apache-2.0

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

<!-- GUAP-ALPHA-START -->
## v1 Alpha Pre-Release & Screenshots

- **Initial v1 Alpha Release (`2026.12.15-6c03`)**: [FS2Rust v1 Alpha (2026.12.15-6c03)](https://github.com/TitanHold/fs2rust/releases/tag/2026.12.15-6c03) *(Windows `x86_64` static CRT + Linux `x86_64`; macOS not currently supported; Windows Sandbox verified `20/20`)*.

| Native Win32 (`fs2rust-win32.exe`) | Cross-Platform Iced 0.14 (`fs2rust-iced`) |
| :---: | :---: |
| ![fs2rust Win32 GUI](https://raw.githubusercontent.com/TitanHold/fs2rust/main/docs/screenshots/fs2rust-win32.png) | ![fs2rust Iced GUI](https://raw.githubusercontent.com/TitanHold/fs2rust/main/docs/screenshots/fs2rust-iced.png) |
<!-- GUAP-ALPHA-END -->

---

## Core Design Goals

1. **Cross-Platform Pure-Rust File, Hash, EXIF & Data Parsers (`search` + `data`):** Both `fs2rust-search` and `fs2rust-data` enforce `#![forbid(unsafe_code)]`, parsing `[MS-SHLLINK]` `.lnk`, multi-algorithm single-pass hashes (`MD5`/`SHA-1`/`SHA-256`/`SHA-512`/`CRC32`), JPEG/TIFF EXIF + GPS IFDs, HTML-to-text, vCard/LDIF/CSV contacts, and `TableTextCompare` diffs natively on Windows and Linux.
2. **Deep NTFS & Storage Telemetry (`ntfs`):** Inspect logical drives, `IOCTL_DISK_PERFORMANCE` counters, ETW `Kernel-File` activity/error streams, `ReadDirectoryChangesW` folder deltas, ATA S.M.A.R.T. & NVMe Health Log Page `0x02`, Alternate Data Streams (`$MFT`/`FindFirstStreamW`), reparse points/hardlinks, Windows `IPropertyStore`, and `$UsnJrnl:$J` (`USN_RECORD_V2`/`V3`).
3. **Policy-Gated Filesystem Mutations (`8` Actions, `7` Rollback-Capable):** `bulk_file_time_apply`, `folder_time_update_apply`, `shortcuts_fix_target`, `shortcuts_delete` (`only_if_broken = true` default guard), `drive_letter_assign`/`remove`, `alternate_stream_delete` (refuses default `::$DATA`), and `property_system_set` require `--dry-run` or `-y --allow-mutating --confirm-destructive`, and fail closed (`-32003` ahead of `-32602` JSON Schema validation) in MCP default read-only mode. Seven actions support compensating `guap/rollback` (`capabilities.experimental.guapRollback = true`) with optional `--rollback-dir <PATH>` persistence on `fs2rust-mcp` (`alternate_stream_delete` is irreversible), and `shortcuts_delete`, `bulk_file_time_apply`, and `folder_time_update_apply` automatically revert earlier batch items in reverse order on partial failure.
4. **Tamper-Evident Exports (`guap-export`):** 7 deterministic formats + dual SHA-256/SHA-512 Merkle `CustodyManifest` archives.

---

## Wiki Directory

- **[Architecture](Architecture)** — 9-crate workspace DAG (`core`, `search`, `ntfs`, `data`, `report`, `mcp`, `cli`, `win32`, `iced`) and `#![forbid(unsafe_code)]` crates.
- **[NTFS, USN, SMART, Data & 24-Tool Matrix](NTFS-USN-SMART-Data-and-24-Tool-Matrix)** — All 24 read-only utilities and 8 mutating ActionCommands.
- **[CLI Reference](CLI-Reference)** — Global policy/filter flags (`--offline`, `--dry-run`, `--allow-mutating`, `--confirm-destructive`, `--custody`) and subcommands.
- **[Dual-GUI Guide (Win32 & Iced)](Dual-GUI-Guide)** — `fs2rust-win32` and `fs2rust-iced` usage and views.
- **[GUI Framework Decision & Comparison](GUI-Framework-Decision-and-Comparison)** — Tradeoffs between WinSafe Win32 and Iced `0.14`.
- **[MCP Server Guide](MCP-Server-Guide)** — JSON-RPC 2.0 `stdio` setup (`2024-11-05`) and all 32 MCP endpoints (`24` ro + `8` mut).
- **[Reports & Forensic Exports](Reports-and-Forensic-Exports)** — Multi-table `fs2rust export`, CWE-1236 formula neutralization, and Merkle `CustodyManifest`.
- **[Validation Rules & Status Codes](Validation-Rules-and-Status-Codes)** — Corrupt `$UsnJrnl`/EXIF/SMART handling, safety guards, and `-32003` gates.
- **[Building, Testing & CI/CD](Building-Testing-and-CI-CD)** — Rust toolchain setup, offline tests, and `guap-e2e` verification.
- **[Security & Stability](Security-and-Stability)** — `#![forbid(unsafe_code)]` core crates, `::$DATA` protection, broken-shortcut guards, and Win32 stability.
