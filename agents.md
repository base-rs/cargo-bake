# Agent instructions

Run `cargo bake agent:context:install` to install dependency context and skills. Use `cargo bake agent:context:list` and `cargo bake agent:context:show` to discover guidance, and apply the skills relevant to the task. Keep repository instructions here; the installer preserves this file.

Before planning or changing behavior, discover and read applicable `design/*.md`. Use `base-design-review` to assess plans and changes, and `base-design-author` when user requirements are introduced, changed, or removed. Review design compliance before opening or updating a pull request.

Use `base-security-audit` when reviewing code for security issues, and record each review in `security/audit-*.md`. Use `base-security-advisory` for vulnerability reports and for findings that may warrant an advisory. Before reporting a security finding, read the relevant `// SECURITY:` comments and `design/*.md`.

## Launcher boundaries

- This package is the `cargo-bake` binary only. It does not depend on the `bake` library and is versioned independently of it; keep it that way.
- Its contract with task binaries is small: it runs the selected binary through `cargo run`, sets `BAKE_PROJECT_ROOT` and the working directory to the project root, and forwards task arguments unchanged. Changing any of these affects every `bake` release, so treat them as public interface.
- `--regenerate` writes a task package that depends on `bake`. Keep its requirement, `BAKE_REQUIREMENT` in `src/project.rs`, to the `bake` releases the generated source supports, not the launcher's own version.
- Read Cargo metadata format 1; do not link Cargo internals.
- Install the launcher from this checkout (`cargo install --path . --locked`) when running this repository's own tasks, so the launcher under review is the one exercised.
