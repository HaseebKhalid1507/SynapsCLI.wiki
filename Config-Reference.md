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
| `thinking` | low/medium/high/xhigh/adaptive | adaptive | Thinking level |
| `theme` | Theme name | default | TUI theme |
| `context_window` | 200k/1m | 200k | Max context window |
| `agent_name` | String | — | Display name in TUI header |
| `favorite_models` | Comma-sep model IDs | — | Pinned in model picker |

### Compaction

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `compaction` | true/false | false | Enable auto-compaction |
| `compaction_model` | Model ID | claude-sonnet-4-6 | Model for summaries |
| `compaction_thinking` | low/med/high | medium | Thinking during compaction |
| `compaction_threshold` | Integer | 5000 | Token threshold |
| `compaction_keep_recent` | Integer | 4 | Messages preserved |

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
| `provider.local` | — | (use provider.local.url) |
| `provider.local.url` | URL | `http://localhost:11434/v1` |

### Server

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `server.token` | String | Auto-generated | Auth token |
| `server.allowed_origins` | Comma-sep URLs | — | CORS origins |
| `server.auto_approve` | true/false | false | Skip tool confirmations |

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
