# Design: 11 - Schema Check

## Config Fields (`ctx.toml`)
```toml
required_keys = ["API_URL"]
required_secrets = ["API_SECRET"]
```

## Command
`ctx check`

## Behavior
1. Load discovered `ctx.toml`.
2. For each key in `required_keys`:
   - Pass if present in active env `settings`; otherwise fail.
3. For each key in `required_secrets`:
   - Pass if present in active env `secret_keys` AND `fetch_secret(...)` returns `Ok(_)`; otherwise fail (distinguish "not declared in secret_keys" vs "missing from OS Keychain").
4. Print `[ok]` or `[missing]` lines (never printing secret values).
5. Exit `0` if all pass; exit `1` if any fail.
