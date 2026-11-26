# Security & Stability Considerations (`fs2rust`)

1. **`#![forbid(unsafe_code)]` Parsing & Data Crates**: `fs2rust-search`, `fs2rust-data`, `fs2rust-report`, `fs2rust-mcp`, `fs2rust-cli`, and `fs2rust-iced` prohibit `unsafe` code at the crate root.
2. **Volume & Primary-Stream Safeguards**: `alternate_stream_delete` protects unnamed `::$DATA` streams, `shortcuts_man_delete` defaults to `only_if_broken = true`, and volume mount changes stay doubly gated.
3. **Spreadsheet Formula Neutralization (CWE-1236)**: Filesystem metadata, filenames, EXIF tags, and CSV/HTML extracts pass through `guap-export` formula neutralization (`=`, `+`, `-`, `@`, `\t`, `\r`, including after whitespace/BOM).
4. **R4 Zero-Credential / Non-Hooking Boundary**: Zero credential recovery or API-hooking patterns exist across `fs2rust` (`0` R4 violations).
5. **RDP & Admin UI Stability**: `fs2rust-win32` embeds `ComCtl v6` `6.0.0.0` `app.manifest` and avoids WebView2/GPU requirements.
