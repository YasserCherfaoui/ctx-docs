# Design: 06 - Env Export

## Command
`ctx export [--json] [--format <json|env>] [--include-secrets]`

## Behavior
1. Resolve format: `--json` maps to `json`; `--format` accepts `json` or `env` (`clap::ValueEnum`). Require one of them.
2. For `json`:
   - Reject `--include-secrets` with a clear error.
   - Output `{ project, env, config, secrets_available }`.
3. For `env`:
   - Format each plain setting in `active_env` as `KEY="VALUE"` (escaping `\`, `"`, `\n`, `\r`).
   - If `--include-secrets` is passed, fetch each key in `secret_keys` from the OS Keychain and include it in the output as `KEY="VALUE"`.
   - Output sorted deterministically.
