# Design: 07 - Run With Injection

## Command
`ctx run -- <command> [args...]`

## Behavior
1. Parse trailing command + args with `#[arg(trailing_var_arg = true, required = true)]`.
2. Load `./ctx.toml` and resolve `active_env`.
3. Build a `BTreeMap<String, String>` containing:
   - All plain settings from `[envs.<active_env>.settings]`.
   - All secret values fetched from OS Keychain for keys in `secret_keys`.
4. Spawn `std::process::Command::new(&cmd[0]).args(&cmd[1..]).envs(&vars).status()`.
5. Exit with the child process exit code (using `std::process::exit(code)` when non-zero).
