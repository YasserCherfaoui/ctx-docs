# Requirements: 07 - Run With Injection

## Goal
Allow developers to run any command with the active project environment's plain settings and OS Keychain secrets injected directly into the child process memory.

## Acceptance Criteria
- `ctx run -- <command> [args...]` loads `./ctx.toml` for the active environment.
- Resolves all plain settings and fetches all secrets listed in `secret_keys` from the OS Keychain.
- Spawns `<command>` with those variables injected into its environment via `std::process::Command::envs`.
- Forwards the child process exit code (and fails cleanly if the command cannot be spawned).
- Never prints secret values to stdout or stderr.
