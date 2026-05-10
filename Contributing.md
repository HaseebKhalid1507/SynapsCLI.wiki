# Contributing

## Quick Start

```bash
git clone https://github.com/HaseebKhalid1507/SynapsCLI.git
cd SynapsCLI
cargo build --release
cargo test --release --lib
```

Requirements: Rust 1.80+, Linux or macOS.

## Branch Model

| Branch | Purpose |
|--------|---------|
| `main` | Stable, merge-only |
| `dev` | Active development |
| `feat/*` | Feature branches off dev |

## Before Submitting

1. `cargo build --release` — 0 warnings
2. `cargo test --release --lib` — all tests pass
3. `cargo clippy --all-targets` — no lint issues
4. Read AGENTS.md — especially "Common Pitfalls" and "Key Patterns"
5. If adding a setting: update all 5 sync points
6. If touching cache logic: verify hit rate hasn't regressed

## Code Style

- Standard `cargo clippy` (no pedantic)
- `#[allow(dead_code)]` requires a comment
- `thiserror` for error types, `anyhow` for binary-level errors
- One file per tool in `src/tools/`
- Tests in `#[cfg(test)] mod tests {}` at file bottom

## What We're Looking For

| Contribution | Notes |
|--------------|-------|
| Bug reports | With reproduction steps |
| New tools | Implement the `Tool` trait (see `src/tools/mod.rs`) |
| New themes | Add to `src/tui/theme/palettes/` |
| MCP configs | Working `mcp.json` setups |
| Extensions | Share useful plugins |
| Provider additions | Add to `src/runtime/openai/registry.rs` |

## Adding Common Things

### New Tool
1. Create `src/tools/my_tool.rs` implementing the `Tool` trait
2. Re-export in `src/tools/mod.rs`
3. Register in `src/tools/registry.rs`

### New Provider
1. Add a `ProviderSpec` to `src/runtime/openai/registry.rs`
2. That's it — router, settings, and model picker all auto-detect

### New Theme
1. Add `Theme::my_theme()` in `src/tui/theme/palettes.rs`
2. Register in the `Theme::builtin()` match arm
3. Add to the `theme_options()` list

### New Setting (5-site sync!)

| Step | File | What to add |
|------|------|-------------|
| 1 | `src/tui/settings/schema.rs` | `SettingDef` entry |
| 2 | `src/tui/mod.rs` | `apply_setting()` match arm |
| 3 | `src/core/config.rs` | `load_config()` parse key |
| 4 | `src/tui/commands.rs` | Slash command (if applicable) |
| 5 | `src/skills/mod.rs` | `BUILTIN_COMMANDS` entry (if applicable) |

## Known Test Quirks

- 7 PTY tests fail under parallel execution due to TTY contention
- Run them with `cargo test --release --lib -- --test-threads=1`
- This is a testing constraint, not a bug

## License

Apache 2.0. By contributing, you agree your work is licensed under it.
