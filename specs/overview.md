# `ctx` Version 1 — Project Specification Overview

## Problem Statement
Large multi-repo projects (e.g., Next.js front office, React Vite back office, Flutter mobile app, Go backend) require developers to juggle multiple `.env` files across separate folders, risking mismatched environments and leaked credentials.

## Solution
`ctx` is a fast, local-first Rust CLI that serves as a single source of truth on the developer's machine:
1. Plain settings live in a readable `./ctx.toml` file.
2. Sensitive secrets live in the operating system's native Keychain/Credential Manager (`keyring`).
3. Structured state is exposed via `ctx export --json` so future tools can consume it directly.

## Core Commands (v1)
1. `ctx init [--name <project-name>]`
2. `ctx use <env>`
3. `ctx set <key> <value> [--secret]` / `ctx get <key> [--secret]`
4. `ctx status`
5. `ctx export --json`
