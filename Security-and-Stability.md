# Security & Stability Considerations (`fs2rust`)

1. **`#![forbid(unsafe_code)]` Parsing & Data Crates**: `fs2rust-search`, `fs2rust-data`, `fs2rust-report`, `fs2rust-mcp`, `fs2rust-cli`, and `fs2rust-iced` prohibit `unsafe` code at the crate root.
2. **Volume, Primary-Stream & Rollback Safeguards**: `alternate_stream_delete` protects unnamed `::$DATA` streams (and marks ADS deletion `restorable: false`), `shortcuts_delete` defaults to `only_if_broken = true`, and volume mount changes stay doubly gated. `fs2rust-mcp` enforces `-32003` policy gates ahead of `-32602` JSON Schema checks, supports `--rollback-dir <PATH>` persistence, implements **7** compensating `guap/rollback` handlers, and performs automatic reverse-order mid-flight rollback on partial failure across `shortcuts_delete`, `bulk_file_time_apply`, and `folder_time_update_apply`.
3. **Spreadsheet Formula Neutralization (CWE-1236)**: Filesystem metadata, filenames, EXIF tags, and CSV/HTML extracts pass through `guap-export` formula neutralization (`=`, `+`, `-`, `@`, `\t`, `\r`, including after whitespace/BOM).
4. **R4 Zero-Credential / Non-Hooking Boundary**: Zero credential recovery or API-hooking patterns exist across `fs2rust` (`0` R4 violations).
5. **RDP & Admin UI Stability**: `fs2rust-win32` embeds `ComCtl v6` `6.0.0.0` `app.manifest` and avoids WebView2/GPU requirements.
