# Releases

## v0.4.0

- Start new task packages with `fn main() -> std::process::ExitCode { bake::main() }`, which reports errors through Bake, and require `bake = ">=0.24"`, the first release with `bake::main()`.
- Warn from `cargo bake --regenerate` when the task binary's `main` does not call `bake::main()`. The file belongs to the project, so it is not changed.
- Drop `--json` from the launcher help, since Bake 0.24 removed it: end a chain with `:: output:json` instead.
- Start task packages with bake::main(), and warn when a task binary does not call it. ([#4](https://github.com/base-rs/cargo-bake/pull/4))
- Declare Rust 1.88, and write an open-ended `bake` requirement into bootstrapped task packages. ([#3](https://github.com/base-rs/cargo-bake/pull/3))

## v0.3.0

- If you installed the launcher from `bake` 0.20 or `socketry-cargo-bake`, run `cargo uninstall bake` or `cargo uninstall socketry-cargo-bake` before `cargo install cargo-bake --locked`; Cargo refuses to install a binary that another installed package provides. Versions 0.1.0 and 0.2.0 of `cargo-bake` were an unrelated tool for Cargo optimization settings.
- Write `bake = ">=0.20, <1"` into task packages created by `cargo bake --regenerate`, rather than the launcher's own version. The launcher in `bake` 0.20 wrote its own version, which no longer matches the library now that they are versioned separately.
- Update to bake-test 0.3.11 and fix the launcher test for current Cargo. ([#1](https://github.com/base-rs/cargo-bake/pull/1))
- Publish the Bake launcher as the standalone `cargo-bake` package, versioned independently of `bake`. ([497a757](https://github.com/base-rs/cargo-bake/commit/497a757503a3fc1b8119a66aed959948a7e2f480))
