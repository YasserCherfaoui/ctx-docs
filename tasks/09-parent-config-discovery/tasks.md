# Tasks: 09 - Parent Config Discovery

- [x] Implement `find_config_path` upward traversal in `src/config.rs`.
- [x] Update `load_from_dir` to use `find_config_path` across all read/write commands.
- [x] Add unit test verifying traversal finds `ctx.toml` from a nested subfolder.
