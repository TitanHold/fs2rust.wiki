# Dual-GUI Guide (`fs2rust-win32` & `fs2rust-iced`)

`fs2rust` includes native Win32 (`fs2rust-win32`) and cross-platform Iced (`fs2rust-iced`) GUIs powered by **`guap-gui-win32`** and **`guap-gui-iced`**:

| Surface | `fs2rust-win32` | `fs2rust-iced` |
| :--- | :--- | :--- |
| **Stack** | Native Win32 virtual `SysListView32` (`LVS_OWNERDATA`) | Pure-Rust `iced 0.14` (`wgpu` + `tiny-skia` CPU fallback) |
| **OS Coverage** | Windows (`x86_64`) | Windows, Linux, macOS |
| **Workspaces** | All 24 tools (`search`, `ntfs`, `data`) + virtualized file/USN tables | Category switcher + offline EXIF/CSV/diff/USN inspection |
| **Filtering & Custody** | `GuapQuery` filter bar, column sorting, hex/JSON pane, 7-format `guap-export` | Paginated `IcedDataGrid`, filter/sort, Merkle custody export |

```powershell
fs2rust gui          # Native Win32 on Windows; Iced on Linux/macOS
fs2rust gui --iced   # Force Iced 0.14 UI on Windows
```
