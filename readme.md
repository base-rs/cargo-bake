# `cargo-bake`

`cargo-bake` provides the `cargo bake` command, which compiles and runs a project's private [Bake](https://github.com/base-rs/bake) task package. Tasks are ordinary Rust functions in a `bake/` binary crate; the launcher finds that crate through Cargo metadata, and Cargo builds and caches it.

## Motivation

A project's task binary depends on the `bake` library and any task libraries it uses, all resolved by Cargo like any other dependency. The launcher only has to find that binary and run it, so it does not link the library and is versioned separately: one installed launcher runs task packages built against any compatible `bake` release.

The `cargo-bake` name previously belonged to an unrelated tool for Cargo optimization settings, published as versions 0.1.0 and 0.2.0. This launcher starts at 0.3.0.

## Usage

Install the launcher:

```sh
cargo install cargo-bake --locked
```

If you installed the launcher from the `bake` package, as `bake` 0.20 provided it, or from `socketry-cargo-bake`, uninstall that package first with `cargo uninstall bake` or `cargo uninstall socketry-cargo-bake`. Cargo refuses to install a binary that another installed package provides.

Create the private task package in a Cargo project:

```sh
cargo bake --regenerate
```

`--regenerate` creates an unpublished `bake/` binary crate that depends on the `bake` library when needed, and adds it to the workspace. Add task libraries with `cargo add --manifest-path bake/Cargo.toml NAME`, then run `cargo bake --regenerate` again: it refreshes a generated module that references the package's unconditional, non-optional, platform-independent direct dependencies, so the linker includes their tasks; project task source is preserved. Then list and run tasks:

```sh
cargo bake --list
cargo bake TASK --help
cargo bake TASK ARGUMENTS
```

See the [Bake readme](https://github.com/base-rs/bake) for writing tasks, chaining them, and using task libraries.

### Discovery and configuration

The launcher reads `cargo metadata --format-version 1 --no-deps` for the nearest project manifest. From a workspace member it defaults to the workspace's `bake/Cargo.toml`. Override the path with:

```toml
[workspace.metadata.bake]
manifest = "development/Cargo.toml"
```

`[package.metadata.bake]` takes precedence for the selected package; its path and execution root are relative to that package. Workspace configuration is relative to the workspace root.

The task package must have one binary, or select it with `package.default-run`. It can belong to the project workspace, or be a separate workspace excluded from the parent. A separate task workspace has its own dependency resolution and lockfile.

### Options

Launcher options go before the task name: `--manifest-path PATH` selects the project manifest, `--offline` disables Cargo network access, `--locked` requires unchanged lockfiles, and `--release` uses Cargo's release profile. Everything from the first task argument onward is forwarded intact, so `--list` and `TASK --help` are answered by the compiled task binary, while `cargo bake --help` explains the launcher without compiling it.

The launcher runs the task binary with `BAKE_PROJECT_ROOT` set and the project root as its working directory. Arguments are passed directly, without a shell, and the child's exit code is preserved.

## Releasing

Prepare a release with `cargo bake cargo:release:patch` (or `minor`, `major`, or `bump --version X.Y.Z`) from a clean checkout of `main`; it bumps the version, commits with the `Release: vVERSION` trailer, validates the candidate, and opens the pull request. After review and merge, GitHub Actions publishes the release when the configured `crates-io` environment approves it, then creates or updates the matching GitHub Release from `releases.md`. Follow the shared [Releasing skill](https://github.com/base-rs/base-project/blob/main/context/releasing.md) for the standard process.

## Releases

<!-- bake-readme:releases:start -->

See [releases.md](releases.md) for the full release history.

### v0.4.0

- Start new task packages with `fn main() -> std::process::ExitCode { bake::main() }`, which reports errors through Bake, and require `bake = ">=0.24"`, the first release with `bake::main()`.
- Warn from `cargo bake --regenerate` when the task binary's `main` does not call `bake::main()`. The file belongs to the project, so it is not changed.
- Drop `--json` from the launcher help, since Bake 0.24 removed it: end a chain with `:: output:json` instead.
- Start task packages with bake::main(), and warn when a task binary does not call it. ([#4](https://github.com/base-rs/cargo-bake/pull/4))
- Declare Rust 1.88, and write an open-ended `bake` requirement into bootstrapped task packages. ([#3](https://github.com/base-rs/cargo-bake/pull/3))

### v0.3.0

- If you installed the launcher from `bake` 0.20 or `socketry-cargo-bake`, run `cargo uninstall bake` or `cargo uninstall socketry-cargo-bake` before `cargo install cargo-bake --locked`; Cargo refuses to install a binary that another installed package provides. Versions 0.1.0 and 0.2.0 of `cargo-bake` were an unrelated tool for Cargo optimization settings.
- Write `bake = ">=0.20, <1"` into task packages created by `cargo bake --regenerate`, rather than the launcher's own version. The launcher in `bake` 0.20 wrote its own version, which no longer matches the library now that they are versioned separately.
- Update to bake-test 0.3.11 and fix the launcher test for current Cargo. ([#1](https://github.com/base-rs/cargo-bake/pull/1))
- Publish the Bake launcher as the standalone `cargo-bake` package, versioned independently of `bake`. ([497a757](https://github.com/base-rs/cargo-bake/commit/497a757503a3fc1b8119a66aed959948a7e2f480))

<!-- bake-readme:releases:end -->

## See Also

- [Bake](https://github.com/base-rs/bake) — composable, typed development tasks for Rust projects.
- [base-project](https://github.com/base-rs/base-project) — shared project tasks and conventions for Base Rust crates.

## Contributing

Please open an issue or pull request on [GitHub](https://github.com/base-rs/cargo-bake).
