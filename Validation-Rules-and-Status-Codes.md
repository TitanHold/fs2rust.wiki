# Validation Rules & Status Codes (`fs2rust`)

- **Hostile Binary & Format Validation**: Truncated `$UsnJrnl` journals, invalid ATA SMART checksums, malformed JPEG/TIFF EXIF IFDs, duplicate key rows in `TableTextCompare`, and zero-byte files return structured diagnostics cleanly without panicking.
- **Safety Boundaries on Mutations**:
  - `alternate_stream_delete` refuses attempts to delete the primary unnamed `::$DATA` file stream.
  - `shortcuts_man_delete` enforces `only_if_broken = true` by default.
  - All 8 `[MUT]` actions refuse execution unless `--dry-run` or `-y --allow-mutating --confirm-destructive` is provided.
- **MCP Error Codes**: `-32003` (`SAFETY REFUSAL` on unpermitted mutating calls), `-32700` (parse error), `-32601` (unknown method/tool), `-32602` (invalid params).
