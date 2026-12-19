# Requirements: 11 - Schema Check

## Goal
Validate that all required plain settings and OS Keychain secrets exist for the active environment without leaking secret values.

## Acceptance Criteria
- Add optional `required_keys: BTreeSet<String>` and `required_secrets: BTreeSet<String>` fields to `Config` (default empty for backwards compatibility).
- `ctx check` verifies every key in `required_keys` exists in the active environment's `settings`.
- `ctx check` verifies every key in `required_secrets` exists in `secret_keys` AND can be retrieved from the OS Keychain (without printing values).
- Prints a clean pass/fail summary for each checked key.
- Exits with status code `0` if all checks pass, or `1` if any required key/secret is missing.
