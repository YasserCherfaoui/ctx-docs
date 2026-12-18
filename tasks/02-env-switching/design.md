# Design: 02 - Environment Switching

## Command
`ctx use <env>`

## Behavior
1. Load `./ctx.toml` (error if missing, suggesting `ctx init`).
2. Save the previous `active_env` value.
3. Set `active_env = <env>` and ensure an entry exists in `envs`.
4. Save `ctx.toml`.
5. Print: `Switched "<project>" environment: <old> -> <new>`.
