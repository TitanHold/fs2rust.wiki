# GUI Framework Decision & Comparison

- **`fs2rust-win32` (`guap-gui-win32`)**: Essential for massive `SearchMyFiles` file inventories, real-time ETW file activity, and `$UsnJrnl` change journals (`LVS_OWNERDATA` handles 25k+ rows smoothly over RDP without GPU or WebView2 overhead; embeds `ComCtl v6` `6.0.0.0` `app.manifest`).
- **`fs2rust-iced` (`guap-gui-iced`)**: Compiles identically on **Linux, macOS, and Windows** (`iced 0.14` + `tiny-skia` software rasterizer), exposing `fs2rust-search` and `fs2rust-data` workflows cross-platform.
