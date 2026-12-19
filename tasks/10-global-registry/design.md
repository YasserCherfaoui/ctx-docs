# Design: 10 - Global Registry

## Schema (`registry.toml`)
```toml
[[projects]]
name = "my-app"
path = "/abs/path/to/my-app"
```

## Command
`ctx projects [--prune]`

## Behavior
1. On `ctx init`, call `registry::register_project(&cfg.project, &cwd)`. Canonicalize `cwd` and deduplicate/update existing entry matching that path.
2. On `ctx projects`:
   - Load `registry.toml` (empty list if it does not yet exist).
   - For each entry, check `path/ctx.toml`:
     - If readable and valid, display `name`, `path`, and `[<active_env>]`.
     - If missing, display `name`, `path`, and `[missing]`.
   - With `--prune`, remove `[missing]` entries, save `registry.toml`, and print how many were pruned.
