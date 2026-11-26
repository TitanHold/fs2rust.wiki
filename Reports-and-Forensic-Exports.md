# Reports & Forensic Exports (`fs2rust-report`)

`fs2rust` formats outputs across **all 7 `guap-export` formats** (`csv`, `tsv`, `json`, `jsonl`, `html`, `html-vertical`, `markdown` *(default)*) and supports multi-table batch exports via `fs2rust export`:

```powershell
fs2rust --offline export --export .\out\fs_bundle
```

Every `export` run emits a **`custody_manifest.json`** containing dual SHA-256 + SHA-512 hashes and a balanced binary Merkle root, while `csv`/`tsv` exports neutralize spreadsheet formula triggers (`=`, `+`, `-`, `@`, `\t`, `\r`) and `html` reports lock scripts behind offline CSP headers (`default-src 'none'`).
