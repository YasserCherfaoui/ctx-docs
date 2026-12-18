# ADR-002: Rust CLI Stack

## Status
Accepted

## Context
The tool must be small in binary size, low in memory usage, fast on cold start, and cross-platform (Linux, macOS, Windows).

## Decision
Build `ctx` in Rust using standard ecosystem crates:
- `clap` (derive) for argument parsing
- `serde` + `toml` for config files
- `keyring` for OS secret storage
- `directories` for cross-platform paths
- `anyhow` for human-readable errors
- `serde_json` for JSON export
