# ADR-001: Local-First Storage (TOML + OS Keychain)

## Status
Accepted

## Context
A developer context CLI needs to be fast, tiny, reliable offline, and secure.

## Decision
- Store non-sensitive configuration in a local `ctx.toml` file.
- Store secrets exclusively in the operating system's native credential store via the `keyring` crate (macOS Keychain, Windows Credential Manager, Linux Secret Service).
- Defer SQLite (`rusqlite`) or optional cloud syncing (Neon / Upstash / GCS) to future versions.

## Consequences
- Zero internet dependency and instant startup.
- Secrets are never written to plain-text config files.
