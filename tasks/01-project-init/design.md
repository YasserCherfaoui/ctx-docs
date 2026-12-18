# Design: 01 - Project Init

## Command
`ctx init [--name <project-name>]`

## Behavior
1. Check if `./ctx.toml` already exists; if yes, return an error via `anyhow`.
2. Resolve project name from `--name` or current working directory name.
3. Write initial `ctx.toml` with `project`, `active_env = "dev"`, and an empty `envs.dev` section.
4. Print confirmation with project name, config path, and active environment.
