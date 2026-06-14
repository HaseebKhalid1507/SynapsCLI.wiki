# Contributing

## Quick Start

```bash
git clone https://github.com/HaseebKhalid1507/SynapsCLI.git
cd SynapsCLI
cargo build --release
cargo test --workspace
```

Requirements: Rust 1.80+, Linux or macOS.

## Workspace Layout

SynapsCLI is a Cargo workspace. The root `Cargo.toml` declares:

```
[workspace]
members = ["crates/agent-core", "crates/agent-engine", "crates/agent-tui"]
```

| Crate | Package | Lib name | Responsibility |
|-------|---------|----------|----------------|
| `crates/agent-core` | `synaps-core` | `agent_core` | Foundation: config, session, auth, protocol, pricing, memory |
| `crates/agent-engine` | `synaps-engine` | `agent_engine` | Runtime: streaming, tools, MCP, skills, extensions, sidecar |
| `crates/agent-tui` | `synaps-tui` | `agent_tui` | Terminal UI (ratatui, crossterm, tachyonfx, syntect) |
| Root (`src/`) | `synaps` | `synaps_cli` | Binary + thin integration layer |

Each crate re-exports its dependencies so internal `synaps_cli::` paths continue to resolve.

**Per-crate testing:**
```bash
cargo test -p synaps-core
cargo test -p synaps-engine
cargo test -p synaps-tui
cargo test --workspace   # everything
```

## Branch Model

| Branch | Purpose |
|--------|---------|
| `main` | Stable, merge-only |
| `dev` | Active development |
| `feat/*` | Feature branches off dev |

## Before Submitting

1. `cargo build --release` — 0 warnings
2. `cargo test --workspace` — all tests pass
3. `cargo clippy --all-targets -- -D warnings` — no lint issues (mirrors CI)
4. Read AGENTS.md — especially "Common Pitfalls" and "Key Patterns"
5. If adding a setting: update all 5 sync points
6. If touching cache logic: verify hit rate hasn't regressed

## CI

`.github/workflows/ci.yml` runs on push to `main`/`dev` and on all PRs:

```
cargo clippy --all-targets -- -D warnings
```

Releases are built by `.github/workflows/release.yml` using **cargo-dist v0.31.0** on a version tag — produces binaries for 4 platforms and publishes to crates.io / Homebrew / AUR / deb.

## Code Style

- Standard `cargo clippy` (no pedantic)
- `#[allow(dead_code)]` requires a comment
- `thiserror` for error types, `anyhow` for binary-level errors
- One file per tool in `crates/agent-engine/src/tools/`
- Tests in `#[cfg(test)] mod tests {}` at file bottom

## What We're Looking For

| Contribution | Notes |
|--------------|-------|
| Bug reports | With reproduction steps |
| New tools | Implement the `Tool` trait (see `crates/agent-engine/src/tools/mod.rs`) |
| New themes | Add to `crates/agent-tui/src/tui/theme/palettes/` |
| MCP configs | Working `mcp.json` setups |
| Extensions | Share useful plugins |
| Provider additions | Add to `crates/agent-engine/src/runtime/openai/registry.rs` |

## Adding Common Things

### New Tool
1. Create `crates/agent-engine/src/tools/my_tool.rs` implementing the `Tool` trait
2. Re-export in `crates/agent-engine/src/tools/mod.rs`
3. Register in `crates/agent-engine/src/tools/registry.rs`

### New Provider
1. Add a `ProviderSpec` to `crates/agent-engine/src/runtime/openai/registry.rs`
2. That's it — router, settings, and model picker all auto-detect

### New Theme
1. Add `Theme::my_theme()` in `crates/agent-tui/src/tui/theme/palettes/`
2. Register in the `Theme::builtin()` match arm
3. Add to the `theme_options()` list

### New Setting (5-site sync!)

| Step | File | What to add |
|------|------|-------------|
| 1 | `crates/agent-tui/src/tui/settings/schema.rs` | `SettingDef` entry |
| 2 | `crates/agent-tui/src/tui/mod.rs` | `apply_setting()` match arm |
| 3 | `crates/agent-core/src/core/config.rs` | `load_config()` parse key |
| 4 | `crates/agent-tui/src/tui/commands.rs` | Slash command (if applicable) |
| 5 | `crates/agent-engine/src/skills/mod.rs` | `BUILTIN_COMMANDS` entry (if applicable) |

## Known Test Quirks

- 7 PTY tests fail under parallel execution due to TTY contention
- Run them with `cargo test --workspace -- --test-threads=1`
- This is a testing constraint, not a bug

## License

Apache 2.0. By contributing, you agree your work is licensed under it.
