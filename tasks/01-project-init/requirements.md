# Requirements: 01 - Project Init

## Goal
Allow a developer to register the current directory as a `ctx` project.

## Acceptance Criteria
- Running `ctx init` creates `./ctx.toml` in the current folder.
- Defaults the project name to the current folder name unless `--name <project-name>` is passed.
- Sets `active_env = "dev"` by default.
- Refuses to overwrite an existing `ctx.toml` and prints a clear error message.
