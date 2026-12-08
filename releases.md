# Releases

## Unreleased

- If you installed the launcher from `bake` 0.20 or `socketry-cargo-bake`, run `cargo uninstall bake` or `cargo uninstall socketry-cargo-bake` before `cargo install cargo-bake --locked`; Cargo refuses to install a binary that another installed package provides. Versions 0.1.0 and 0.2.0 of `cargo-bake` were an unrelated tool for Cargo optimization settings.
- Write `bake = ">=0.20, <1"` into task packages created by `cargo bake --regenerate`, rather than the launcher's own version. The launcher in `bake` 0.20 wrote its own version, which no longer matches the library now that they are versioned separately.
