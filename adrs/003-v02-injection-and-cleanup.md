# ADR-003: v0.2 Secret Injection & Dependency Cleanup

## Status
Accepted

## Context
As `ctx` grows beyond reading and storing individual values, developers need a safe way to run local dev servers and scripts with all active settings and secrets loaded, without writing plain-text `.env` files to disk. In addition, the `directories` crate added in v0.1.0 remained unused, producing a compiler warning on every build.

## Decision
1. **In-memory secret injection (`ctx run -- <cmd>`):** Resolve plain settings from `ctx.toml` and secret values from the OS Keychain directly into the spawned child process environment via `std::process::Command::envs`. Secrets are never written to disk and never echoed to stdout/stderr by `ctx`.
2. **Explicit opt-in for `.env` secret export:** Keep `ctx export --json` backwards compatible and add `ctx export --format env`. Neither format includes secret values by default; `--include-secrets` must be explicitly passed with `--format env`.
3. **Remove unused `directories` dependency:** Remove `directories = "5"` from `Cargo.toml` so `cargo build` and `cargo test` stay warning-free. Global project registry/config paths are deferred to v0.3.

## Consequences
- Zero plain-text secret files required for normal local development.
- Clean, warning-free Rust builds across Linux, macOS, and Windows.
- `directories` can be re-introduced when v0.3 adds a global project registry.
