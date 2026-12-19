# Design: 08 - Unset & List

## Commands
- `ctx unset <key> [--secret]`
- `ctx list`

## Behavior
### `ctx unset`
1. Load `./ctx.toml`.
2. If `--secret`:
   - Verify `<key>` exists in `secret_keys` (error cleanly if missing).
   - Delete the OS Keychain entry via `keyring::Entry::delete_credential()`.
   - Remove `<key>` from `secret_keys` and save `ctx.toml`.
3. Otherwise:
   - Remove `<key>` from `settings` (if missing, hint `--secret` if it exists in `secret_keys`, else error cleanly).
   - Save `ctx.toml`.

### `ctx list`
1. Load `./ctx.toml`.
2. Iterate over `cfg.envs.keys()` (sorted deterministically via `BTreeMap`).
3. Print `* <env>` for the active environment and `  <env>` for all others.
