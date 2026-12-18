# Requirements: 05 - JSON Export

## Goal
Expose active project context as valid JSON so future CLIs and multi-repo scripts can consume it automatically.

## Acceptance Criteria
- `ctx export --json` writes valid JSON to stdout.
- Includes `project`, `env`, `config`, and `secrets_available`.
- Never includes actual secret values in the JSON output.
