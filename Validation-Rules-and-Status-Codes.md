# Validation Rules & Status Codes (`fs2rust`)

- **Hostile Binary & Format Validation**: Truncated `$UsnJrnl` journals, invalid ATA SMART checksums, malformed JPEG/TIFF EXIF IFDs, duplicate key rows in `TableTextCompare`, and zero-byte files return structured diagnostics cleanly without panicking.
- **Safety Boundaries on Mutations**:
  - `alternate_stream_delete` refuses attempts to delete the primary unnamed `::$DATA` file stream.
  - `shortcuts_delete` enforces `only_if_broken = true` by default.
  - All 8 `[MUT]` actions refuse execution unless `--dry-run` or `-y --allow-mutating --confirm-destructive` is provided.
- **MCP Error Codes, Precedence & Schema Parity**: Policy gates (`-32003` `SAFETY REFUSAL`) execute **before** pre-execution JSON Schema parameter validation (`-32602` `Invalid params`) on both `tools/call` and `guap/rollback`. Parse errors return `-32700`, unknown methods/tools return `-32601`, and non-restorable `guap/rollback` snapshots (such as `alternate_stream_delete` or unmapped `drive_letter_remove`) return `-32602` once policy permits execution. `bulk_file_time_apply` accepts union `["array", "string"]` attribute specs (`"RH"` or `["A"]`), and `fs2rust-cli` omits unset `max_depth` (`null`) values on `folder_time_update_apply`.
