# Requirements: 09 - Parent Config Discovery

## Goal
Allow developers to run `ctx` commands from any nested subdirectory inside a project workspace.

## Acceptance Criteria
- Config loading walks upward from `std::env::current_dir()` until `ctx.toml` is found or the filesystem root is reached.
- If no `ctx.toml` is found, return a clear error suggesting `ctx init`.
- `ctx init` continues to create `./ctx.toml` strictly in the current directory.
- `ctx status`, `ctx use`, `ctx set`, `ctx get`, `ctx unset`, `ctx list`, `ctx run`, `ctx export`, and `ctx check` all use the discovered `ctx.toml`.
