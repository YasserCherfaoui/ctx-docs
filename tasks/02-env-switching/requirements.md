# Requirements: 02 - Environment Switching

## Goal
Allow switching the active environment (`dev`, `staging`, `prod`, etc.) with a single command.

## Acceptance Criteria
- `ctx use <env>` updates `active_env` in `./ctx.toml`.
- Creates the target environment section if it does not yet exist.
- Fails cleanly with a helpful message if `./ctx.toml` is missing.
