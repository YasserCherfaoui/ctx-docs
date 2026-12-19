# ADR-004: v0.3 Parent Discovery, Global Registry, and Schema Validation

## Status
Accepted

## Context
As multi-repo workspaces grow, developers frequently run commands inside nested subdirectories (e.g., `apps/web` or `services/api`) rather than the folder containing `ctx.toml`. They also work across multiple separate projects and need a way to track them and validate that required environment keys and secrets are present before starting work.

## Decision
1. **Upward `ctx.toml` discovery:** Config loading walks upward from `current_dir()` to the filesystem root until a `ctx.toml` is found. `ctx init` remains strict and always creates `./ctx.toml` in the current working directory.
2. **Global project registry (`registry.toml`):** Re-introduce `directories = "5"` strictly to resolve the OS-standard config directory (`ProjectDirs::from("", "", "ctx")`). `ctx init` auto-registers `{ name, path }` deduplicated by canonical path. `ctx projects` lists registered projects and marks removed ones `[missing]`; `--prune` deletes stale entries.
3. **Required keys validation (`ctx check`):** Add optional `required_keys` and `required_secrets` sets to `Config` (defaulting to empty for full backwards compatibility with v0.1/v0.2 configs). `ctx check` verifies presence of required settings and retrieves required secrets from the OS Keychain without ever printing secret values, exiting `0` on success or `1` on failure.

## Consequences
- Commands work smoothly from any nested folder inside a workspace.
- Developers can discover and prune projects across their machine without leaving the CLI.
- CI and local onboarding can catch missing keys or secrets early via `ctx check`.
