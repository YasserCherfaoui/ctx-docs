# Tasks: 06 - Env Export

- [x] Add `ExportFormat` (`json`, `env`), `--format`, and `--include-secrets` options to `ctx export` in `src/main.rs`.
- [x] Implement `.env` escaping and formatting in `src/commands/export.rs`.
- [x] Guard `--include-secrets` so it is only allowed with `--format env`.
- [x] Add unit tests for `env` formatting, escaping, and secret exclusion/inclusion.
