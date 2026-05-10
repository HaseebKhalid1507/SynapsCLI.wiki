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
| `thinking` | low/medium/high/xhigh/adaptive | None (model default) | Thinking level |
| `theme` | Theme name | default | TUI theme |
| `context_window` | 200k/1m/integer | None (model default) | Max context window |
| `agent_name` | String | — | Display name in TUI header |
| `favorite_models` | Comma-sep model IDs | — | Pinned in model picker |

### Compaction

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `compaction_model` | Model ID | claude-sonnet-4-6 | Model used for /compact summaries |

### Tool Limits

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `bash_timeout` | Integer (seconds) | 30 | Default bash command timeout |
| `bash_max_timeout` | Integer (seconds) | 300 | Maximum allowed bash timeout |
| `subagent_timeout` | Integer (seconds) | 300 | Seconds before a subagent is cancelled |
| `api_retries` | Integer | 3 | Retries on transient API errors |
| `max_tool_output` | Integer (bytes) | 30000 | Max bytes captured from tool output |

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

### Plugins

| Key | Values | Description |
|-----|--------|-------------|
| `disabled_plugins` | Comma-sep names | Plugins to skip |
| `disabled_skills` | Comma-sep names | Skills to skip |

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
