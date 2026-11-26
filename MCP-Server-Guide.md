# MCP Server Guide (`fs2rust-mcp`)

`fs2rust-mcp` exposes **32 MCP endpoints** (**24 read-only tools + 8 mutating ActionCommands**) over JSON-RPC 2.0 `stdio` (`2024-11-05`) via `guap-mcp`.

```powershell
fs2rust mcp --tools
```

## 1. Read-Only Tools (`24` Total, `readOnlyHint: true`)

- **`search` (`6`)**: `search_my_files`, `bulk_file_changer`, `folder_time_update`, `folders_report`, `shortcuts_man`, `hash_my_files`
- **`ntfs` (`11`)**: `drive_letter_view`, `disk_counters_view`, `file_activity_watch`, `folder_changes_view`, `file_access_error_view`, `app_read_write_counter`, `disk_smart_view`, `alternate_stream_view`, `ntfs_links_view`, `property_system_view`, `usn_journal_view`
- **`data` (`7`)**: `fs2rust.data.csv_file_view`, `fs2rust.data.table_text_compare`, `fs2rust.data.getnir`, `fs2rust.data.exif_data_view`, `fs2rust.data.simple_code_generator`, `fs2rust.data.html_as_text`, `fs2rust.data.addr_view`

## 2. Policy-Gated Mutating Actions (`8` Total, `[MUT]`, `-32003` Guarded)

Refused in default `PolicyMode::ReadOnlyOnly` unless explicitly permitted and confirmed:
- `bulk_file_changer_apply`, `folder_time_update_apply`
- `shortcuts_man_fix_target`, `shortcuts_man_delete` *(defaults `only_if_broken = true`)*
- `drive_letter_assign`, `drive_letter_remove`
- `alternate_stream_delete` *(refuses default unnamed `::$DATA` primary stream)*
- `property_system_set`
