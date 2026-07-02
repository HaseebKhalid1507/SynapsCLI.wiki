# Config Reference

Complete reference for `~/.synaps-cli/config`.

## Format

Plain `key = value` format. One setting per line. Comments with `#`.

```
# This is a comment
model = claude-sonnet-4-6
thinking = high
```

## All Settings

### Core

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `model` | Any model ID | claude-sonnet-4-6 | Default model |
| `thinking` | low/medium/high/xhigh/adaptive/integer | None (off) | Extended thinking budget. Named levels: low=2048, medium=4096, high=16384, xhigh=32768 tokens. `adaptive` lets the model decide. |
| `context_window` | 200k/1m/integer | None (model default) | Override auto-detected context window in tokens |
| `compaction_model` | Model ID | claude-sonnet-4-6 | Model used for /compact summaries |
| `theme` | Theme name | default | TUI theme |
| `agent_name` | String | — | Display name in TUI header |
| `identity` | String | — | System prompt preamble injected before all other system content |
| `favorite_models` | Comma-sep model IDs | — | Pinned in model picker |

### Telemetry

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `telemetry` | off / basic / full | off | Local-only per-request API logging. `basic` records timing, token usage, and cost. `full` additionally records rate-limit headers and cache-diagnostics results. Writes one JSON record per API call to `~/.cache/synaps/api-log.jsonl` (mode 0600, rotated at 50 MB). Disabled by default — no data leaves your machine. |
| `cache_diagnostics` | true / false | false | Opt into Anthropic's cache-diagnosis beta. Reports cache miss reasons in telemetry records (`full` level) and startup warnings. |

### Caching

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `cache_ttl` | 5m / 1h / hybrid | 5m | Prompt-cache TTL strategy. `1h` keeps the cache warm across long gaps (writes cost 2.0× input vs 1.25× for 5m); `hybrid` uses 1h for the stable tools/system prefix and 5m for the per-turn message tail. Anthropic models only. See [Cost & Pricing](Cost-and-Pricing). |

### Tool Limits

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `bash_timeout` | Integer (seconds) | 30 | Default bash command timeout |
| `bash_max_timeout` | Integer (seconds) | 300 | Maximum allowed bash timeout |
| `subagent_timeout` | Integer (seconds) | 300 | Seconds before a subagent is cancelled |
| `api_retries` | Integer | 3 | Retries on transient API errors |
| `max_tool_output` | Integer (chars) | 30000 | Maximum characters of tool output that enter conversation history. Applied **after** the `after_tool_call` extension hook fires (compress-then-truncate ordering), so a compression extension sees the full buffered output before this cap is applied. |

### Shell Sessions

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `shell.max_sessions` | Integer | 5 | Max concurrent shell sessions |
| `shell.idle_timeout` | Integer (seconds) | 600 | Shell session idle timeout |
| `shell.readiness_timeout_ms` | Integer (ms) | 300 | Shell readiness wait |
| `shell.max_readiness_timeout_ms` | Integer (ms) | 10000 | Max shell readiness wait |
| `shell.default_rows` | Integer | 24 | Default PTY rows |
| `shell.default_cols` | Integer | 80 | Default PTY columns |
| `shell.readiness_strategy` | timeout/prompt/hybrid | hybrid | Strategy for detecting shell readiness |
| `shell.max_output` | Integer (bytes) | 30000 | Max shell output bytes captured |

### Providers

| Key | Format | Example |
|-----|--------|---------|
| `provider.groq` | API key | `gsk_...` |
| `provider.cerebras` | API key | `csk_...` |
| `provider.nvidia` | API key | `nvapi-...` |
| `provider.openrouter` | API key | `sk-or-v1-...` |
| `provider.google` | API key | — |
| `provider.together` | API key | — |
| `provider.fireworks` | API key | — |
| `provider.local.url` | URL | `http://localhost:11434/v1` |

The `provider.` prefix is stripped and the remainder is used as the key in the provider map. For example, `provider.local.url` stores the value under the key `local.url`.

### Server

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `server.token` | String | Auto-generated | Auth token |
| `server.allowed_origins` | Comma-sep URLs | — | CORS origins |
| `server.auto_approve_confirms` | true/false | false | Skip tool confirmations |
| `server.max_message_size` | Integer (bytes) | Derived from context_window | Max WebSocket message bytes |

### Keybinds

| Key | Format | Example |
|-----|--------|---------|
| `keybind.{KEY}` | /command or "disabled" | `keybind.F5 = /compact` |
| `sidecar_toggle_key` | Key name | F8 |

### Bridge

Optional best-effort mirroring of watcher heartbeats over a local UDS bridge daemon. All keys are off/unset by default.

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `bridge.uds_path` | Path | `~/.synaps-cli/bridge/control.sock` | Path to the bridge daemon's Unix domain socket |
| `bridge.heartbeat_mirror` | true / false | false | Mirror every watcher heartbeat tick via a `heartbeat_emit` JSON-RPC call over the socket |
| `bridge.heartbeat_timeout_ms` | Integer (ms) | — | Per-call timeout covering connect + write + read. Errors are logged at debug level only |

### Plugins

| Key | Values | Description |
|-----|--------|-------------|
| `disabled_plugins` | Comma-sep names | Plugins to skip at load time |
| `disabled_skills` | Comma-sep names | Skills to skip at load time |

## Notes

- The config file key for thinking budget is `thinking` (e.g. `thinking = high`), not `thinking_budget`.
- `compaction_model` defaults to `claude-sonnet-4-6` when unset; set it explicitly to use a different model for `/compact`.
- `telemetry` logging is entirely local — nothing is sent to Anthropic or any third party. See [Privacy & Security](Privacy-and-Security).
- SynapsCLI uses **rustls** (not OpenSSL) for TLS — no system OpenSSL dependency required.

## File Locations

| Profile | Config Path |
|---------|-------------|
| Default | `~/.synaps-cli/config` |
| Named | `~/.synaps-cli/{profile}/config` |

Set `SYNAPS_PROFILE=work` to use `~/.synaps-cli/work/config`.

## Security

- Config files stored with 0600 permissions
- Contains API keys — never commit to version control
- Add to `.gitignore`: `~/.synaps-cli/config`
