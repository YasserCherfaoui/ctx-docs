# Requirements: 03 - Config & Secrets

## Goal
Store and retrieve regular settings in `ctx.toml` and sensitive secrets in the OS Keychain.

## Acceptance Criteria
- `ctx set <key> <value>` stores a plain-text value in `ctx.toml` under the active environment.
- `ctx set <key> <value> --secret` stores the value in the OS Keychain via `keyring` and records only the key name in `ctx.toml`.
- `ctx get <key>` prints the plain-text value; `ctx get <key> --secret` retrieves and prints the value from the OS Keychain.
- `ctx set --secret` masks the secret value in terminal output.
