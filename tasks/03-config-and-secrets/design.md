# Design: 03 - Config & Secrets

## Commands
- `ctx set <key> <value> [--secret]`
- `ctx get <key> [--secret]`

## Keychain Namespacing
Store secrets using service/account naming: `ctx:<project>:<env>:<key>`.

## Security Rule
Never write secret values to `ctx.toml`. Only store the key name in `secret_keys`.
