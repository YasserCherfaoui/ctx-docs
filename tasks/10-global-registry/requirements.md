# Requirements: 10 - Global Registry

## Goal
Track initialized `ctx` projects across the developer's machine in a local OS-standard registry file.

## Acceptance Criteria
- Re-add `directories = "5"` and store `registry.toml` inside `ProjectDirs::from("", "", "ctx").config_dir()`.
- `ctx init` automatically registers `{ name, path }` in `registry.toml`, deduplicating by canonical path.
- `ctx projects` lists every registered project, its path, and its current `active_env`.
- If a registered directory or `ctx.toml` no longer exists, mark it `[missing]` instead of failing.
- `ctx projects --prune` removes `[missing]` entries from `registry.toml`.
