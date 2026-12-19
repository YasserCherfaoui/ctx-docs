# Requirements: 08 - Unset & List

## Goal
Allow developers to remove settings/secrets and inspect all configured environments in `ctx.toml`.

## Acceptance Criteria
- `ctx unset <key>` removes `<key>` from `[envs.<env>.settings]` in `ctx.toml` (errors cleanly if missing).
- `ctx unset <key> --secret` removes `<key>` from `secret_keys` in `ctx.toml` and deletes the entry from the OS Keychain via `keyring`.
- `ctx list` prints all environment names in `ctx.toml`, marking the active environment with `* ` (e.g. `* dev`).
