# NTFS, USN, SMART, Data & 24-Tool Matrix

`fs2rust` provides **24 read-only inspection utilities** across `search` (6), `ntfs` (11), and `data` (7), paired with **8 policy-gated mutating ActionCommands** (`32` MCP endpoints total).

---

## 1. Filesystem Search, Hashing, Timestamps & Shortcuts (`fs2rust search` — 6 Tools)

| Subcommand / MCP ID | Equivalent | Description |
| :--- | :--- | :--- |
| `search files` (`search_my_files`) | `SearchMyFiles` | Search files and directories with wildcards, size/time/attribute filters, text/regex/binary content grep, SHA-256 duplicate grouping |
| `search bulk-time` (`bulk_file_changer`) | `BulkFileChanger` | Preview bulk file/folder timestamp and attribute changes *(ReadOnly dry-run; apply via `bulk_file_changer_apply` `[MUT]`)* |
| `search folder-time` (`folder_time_update`) | `FolderTimeUpdate` | Preview bottom-up folder timestamp updates from newest child files *(apply via `folder_time_update_apply` `[MUT]`)* |
| `search report` (`folders_report`) | `FoldersReport` | Compute directory logical size, allocated/compressed size on disk, file/subfolder counts, parent percentage |
| `search shortcuts` (`shortcuts_man`) | `ShortcutsMan` | Parse `[MS-SHLLINK]` `.lnk` shortcuts & detect broken targets *(fix/delete via `shortcuts_man_fix_target`/`delete` `[MUT]`)* |
| `search hash` (`hash_my_files`) | `HashMyFiles` | Compute MD5, SHA-1, SHA-256, SHA-512, and CRC32 in a single streaming read pass and group identical files |

---

## 2. NTFS, Volumes, ETW, SMART & USN Journal (`fs2rust ntfs` — 11 Tools)

| Subcommand / MCP ID | Equivalent | Description |
| :--- | :--- | :--- |
| `ntfs drives` (`drive_letter_view`) | `DriveLetterView` | Logical drives, volume GUIDs, capacities, DOS targets, `MountedDevices` *(`drive_letter_assign`/`remove` `[MUT]`)* |
| `ntfs counters` (`disk_counters_view`) | `DiskCountersView` | Physical/logical disk read/write counters and queue depth via `IOCTL_DISK_PERFORMANCE` |
| `ntfs file-watch` (`file_activity_watch`) | `FileActivityWatch` | Real-time file system read/write/open/close activity via `Microsoft-Windows-Kernel-File` ETW |
| `ntfs folder-watch` (`folder_changes_view`) | `FolderChangesView` | File/folder creations, deletions, modifications, renames via `ReadDirectoryChangesW` or snapshot diff |
| `ntfs access-err` (`file_access_error_view`) | `FileAccessErrorView` | Failed file open/read/write/delete operations via ETW Kernel-File `OperationEnd` non-zero `NTSTATUS` |
| `ntfs app-io` (`app_read_write_counter`) | `AppReadWriteCounter` | Per-application read/write operations and byte rates via `GetProcessIoCounters` |
| `ntfs smart` (`disk_smart_view`) | `DiskSmartView` | ATA S.M.A.R.T. attributes/thresholds and NVMe Health Log Page `0x02` telemetry |
| `ntfs ads` (`alternate_stream_view`) | `AlternateStreamView` | NTFS Alternate Data Streams via `FindFirstStreamW` or offline `$MFT` *(`alternate_stream_delete` `[MUT]`)* |
| `ntfs links` (`ntfs_links_view`) | `NTFSLinksView` | NTFS symbolic links, directory junctions, reparse points, and hardlinks |
| `ntfs props` (`property_system_view`) | `PropertySystemView` | Windows Property System metadata via `IPropertyStore` *(`property_system_set` `[MUT]`)* |
| `ntfs usn` (`usn_journal_view`) | — | Query and read NTFS Change Journal (`$UsnJrnl:$J`) `USN_RECORD_V2`/`V3` records |

---

## 3. Structured Data, EXIF, GetNir & Text Diffing (`fs2rust data` — 7 Tools)

| Subcommand / MCP ID | Equivalent | Description |
| :--- | :--- | :--- |
| `data csv` (`fs2rust.data.csv_file_view`) | `CSVFileView` | Dynamic CSV/TSV viewer with auto-delimiter, encoding detection, typed column inference |
| `data diff` (`fs2rust.data.table_text_compare`) | `TableTextCompare` | Compare two CSV/TSV/JSONL/`TableData` inputs by key columns or row position |
| `data getnir` (`fs2rust.data.getnir`) | `GetNir` | Evaluate NirSoft-style tabular queries (`columns`, `where`, `sort`, `top`) and format outputs |
| `data exif` (`fs2rust.data.exif_data_view`) | `ExifDataView` | Pure-Rust JPEG `APP1` and TIFF `IFD0`/`Exif`/`GPS`/`Interop`/`IFD1` EXIF metadata parser |
| `data codegen` (`fs2rust.data.simple_code_generator`) | `SimpleCodeGenerator` | Template-based snippet generator from regex captures, CSV, JSON, or `TableData` |
| `data html2text` (`fs2rust.data.html_as_text`) | `HTMLAsText` | Pure-Rust HTML-to-text extractor preserving headings, lists, tables, preformatted blocks, link footnotes |
| `data addr` (`fs2rust.data.addr_view`) | `AddrView` | Pure-Rust contact book reader for vCard (`.vcf`), LDIF (`.ldif`), and contact CSV files |
