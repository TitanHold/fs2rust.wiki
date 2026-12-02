# MCP Server Guide (`fs2rust-mcp`)

`fs2rust-mcp` exposes **32 MCP endpoints** (**24 read-only tools + 8 mutating ActionCommands**) over JSON-RPC 2.0 `stdio` (`2024-11-05`) via `guap-mcp`, and advertises `capabilities.experimental.guapRollback = true` during `initialize`.

```powershell
fs2rust mcp --tools
fs2rust-mcp --offline --allow-mutating --rollback-dir ./rollbacks
```

### Standalone `fs2rust-mcp` Flags

| Flag | Purpose |
|---|---|
| `--tools` | Dump all 32 MCP tool/action JSON schemas and exit |
| `--allow-mutating` | Enable `PolicyMode::AllowMutating` (still requires `confirm_destructive: true` per live mutation or `guap/rollback`) |
| `--dry-run-only` | Enable `PolicyMode::DryRunOnly` (overrides `--allow-mutating`; permits `dry_run: true` previews only) |
| `--offline` | Activate deterministic offline synthetic backends |
| `--root <PATH>` | Repeatable root path for search, folder-time, and shortcut providers |
| `--rollback-dir <PATH>` | Persist `*.rollback.json` `RollbackSnapshot` receipts across server restarts |

## 1. Read-Only Tools (`24` Total, `readOnlyHint: true`)

- **`search` (`6`)**: `search_files`, `bulk_file_time`, `folder_time_update`, `folders_report`, `shortcuts_view`, `hash_files`
- **`ntfs` (`11`)**: `drive_letter_view`, `disk_counters_view`, `file_activity_watch`, `folder_changes_view`, `file_access_error_view`, `app_read_write_counter`, `disk_smart_view`, `alternate_stream_view`, `ntfs_links_view`, `property_system_view`, `usn_journal_view`
- **`data` (`7`)**: `fs2rust.data.addr_view`, `fs2rust.data.csv_file_view`, `fs2rust.data.exif_data_view`, `fs2rust.data.html_as_text`, `fs2rust.data.query`, `fs2rust.data.simple_code_generator`, `fs2rust.data.table_text_compare`

## 2. Policy-Gated Mutating Actions (`8` Total, `[MUT]`, `-32003` Guarded)

Refused in default `PolicyMode::ReadOnlyOnly` unless explicitly permitted and confirmed (`-32003` policy checks execute **before** `-32602` JSON Schema validation):
- `bulk_file_time_apply` *(accepts both flag strings and string arrays on `set_attributes`/`clear_attributes`)*, `folder_time_update_apply`
- `shortcuts_fix_target`, `shortcuts_delete` *(defaults `only_if_broken = true`)*
- `drive_letter_assign`, `drive_letter_remove`
- `alternate_stream_delete` *(refuses default unnamed `::$DATA` primary stream)*
- `property_system_set`

## 3. `guap/rollback` (`7` Restorable / `1` Non-Restorable) & Mid-Flight Batch Recovery

- **Restorable (`7`)**: `bulk_file_time_apply`, `folder_time_update_apply`, `shortcuts_fix_target`, `shortcuts_delete`, `drive_letter_assign`, `drive_letter_remove` *(restorable when a prior mount mapping existed; unmapped targets emit `restorable: false`)*, `property_system_set`.
- **Non-Restorable (`1`, `restorable: false`)**: `alternate_stream_delete` (deleted ADS payload cannot be reconstructed via `guap/rollback`; fails with `-32602` after `-32003` policy checks).
- **Mid-Flight Batch Rollback (`3` Loops)**: On partial batch failure, `shortcuts_delete` restores previously deleted `.lnk` files in reverse order, `bulk_file_time_apply` reverts earlier timestamps/attributes (re-locking `ReadOnly` when unlocked) in reverse order, and `folder_time_update_apply` reverts earlier folder timestamps in reverse order.
