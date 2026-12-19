# Tasks: 10 - Global Registry

- [x] Re-add `directories = "5"` to `Cargo.toml`.
- [x] Implement `src/registry.rs` with load/save/register/prune helpers.
- [x] Auto-register projects on `ctx init`.
- [x] Implement `src/commands/projects.rs` and wire `ctx projects [--prune]` in `src/main.rs`.
- [x] Add unit tests for registry add, deduplicate, and prune logic using a temp file path.
