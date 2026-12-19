# Design: 09 - Parent Config Discovery

## Behavior
1. Implement `find_config_path(start_dir: &Path) -> Option<PathBuf>` in `src/config.rs` using `dir.ancestors()`.
2. Update `load_from_dir(start_dir: &Path)` to use `find_config_path(start_dir)` and return `(Config, PathBuf)` pointing to the discovered `ctx.toml`.
3. Keep `init_at(dir: &Path, ...)` checking only `dir.join("ctx.toml")`.
