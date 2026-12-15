# Building, Testing & CI/CD (`fs2rust`)

Requires **Rust `1.89+`** (`edition = "2024"`) and sibling `../guap-kit` checkout:

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --offline -- -D warnings
cargo check --workspace --offline
cargo test --workspace --offline

# Verify 24-tool + 8-action catalog & 32 MCP endpoints
cargo run --offline -p fs2rust-cli -- list
cargo run --offline -p fs2rust-cli -- mcp --tools
```

Cross-workspace E2E & R4 gate via `guap-e2e`:

```powershell
cargo run --offline --bin guap-e2e -- --all --r4-check --target fs2rust --json
```

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

---

## GitHub Actions CI, CodeQL & Policy G10 Releases

- **`.github/workflows/ci.yml`**: Cross-platform CI (`ubuntu-latest`, `windows-latest`) running `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test --workspace`, release builds, and `cargo-deny` (`advisories bans licenses sources`).
- **`.github/workflows/codeql.yml`**: Automated GitHub CodeQL static security scanning covering Rust source code and GitHub Actions workflows on pushes, pull requests, and weekly schedules.
- **`.github/workflows/release.yml`**: Multi-target release pipeline governed by **GUAP Policy G10** (`YYYY.MM.DD-<h4 >` UTC date + 4-character lowercase commit SHA Git tags; Cargo SemVer `YYYY.M.D+<h4 >`) with protected `release-approval` environments, MSVC CFG + `/CETCOMPAT` hardening, `SBOM-crates.txt`, and `SHA256SUMS.txt`.
