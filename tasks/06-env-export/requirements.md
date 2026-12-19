# Requirements: 06 - Env Export

## Goal
Allow exporting active environment settings in `.env` format while preserving full backwards compatibility with `ctx export --json`.

## Acceptance Criteria
- `ctx export --json` continues to work identically to v0.1.
- `ctx export --format json` produces the same JSON output as `--json`.
- `ctx export --format env` prints `KEY="VALUE"` lines suitable for `.env` files, properly escaping quotes/backslashes/newlines.
- Secret values are omitted by default in both formats.
- `ctx export --format env --include-secrets` fetches secret values from the OS Keychain and includes them in the output.
- Passing `--include-secrets` with JSON format is rejected so secrets are never accidentally leaked in JSON.
