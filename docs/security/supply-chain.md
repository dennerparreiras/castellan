# Supply chain

- Dependencies are pinned by `Cargo.lock`, which is committed.
- `deny.toml` allows a short license list, denies yanked crates, denies wildcard versions, and allows only crates.io.
- GitHub Actions are pinned by full commit SHA. See `.github/workflows/`.
- `cargo deny` runs in the `security` workflow. It is not part of `cargo xtask ci` because the local machine may not have the `cargo-deny` binary.
- `deny.toml` ignores four unmaintained advisories that come only from Tauri's Linux GTK and D-Bus stack (`proc-macro-error`, `zvariant`, `zbus_names`, `zvariant_derive`). Castellan ships Windows binaries. Revisit those ignores when Tauri leaves gtk 0.18 and zbus 5.
- No minisign private key and no Authenticode certificate are in the tree. Do not add them.
- Releases are not signed yet. [verifying-releases.md](verifying-releases.md) says so.
