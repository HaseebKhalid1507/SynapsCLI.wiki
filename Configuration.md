# Configuration

SynapsCLI is configured through a plain-text `key = value` file. No TOML, no JSON — one key per line.

---

## File Location

| Scenario | Path |
|---|---|
| Default | `~/.synaps-cli/config` |
| With `SYNAPS_PROFILE` set | `~/.synaps-cli/{profile}/config` |

The base directory can be overridden with the `SYNAPS_BASE_DIR` environment variable.

---

## Profile System

Profiles let you maintain separate configurations — for example, one for work and one for personal use.

```sh
# Activate a profile
export SYNAPS_PROFILE=work
```

With `SYNAPS_PROFILE=work` set, SynapsCLI reads from `~/.synaps-cli/work/config`. If a key is absent in the profile config, SynapsCLI **does not** fall back to the root config — the profile file is self-contained.

**Typical layout:**

```
~/.synaps-cli/
├── config              # default profile
├── work/
│   └── config          # SYNAPS_PROFILE=work
└── personal/
    └── config          # SYNAPS_PROFILE=personal
```

---

## Example Config

```ini
model = claude-sonnet-4-6
thinking = high
theme = neon-rain
agent_name = MyAgent

# Compaction
compaction_model = claude-sonnet-4-6

# Tool limits
bash_timeout = 30
bash_max_timeout = 300
subagent_timeout = 300
api_retries = 3
max_tool_output = 30000

# Provider keys
provider.groq = gsk_...
provider.cerebras = csk_...

# Keybinds
sidecar_toggle_key = F8
keybind.clear = ctrl+l
```

Lines beginning with `#` are comments and are ignored.

---

## All Settings

### Core

| Key | Values | Default | Description |
|---|---|---|---|
| `model` | e.g. `claude-sonnet-4-6`, `claude-opus-4-7` | — | Default model for new sessions |
| `thinking` | `low` `medium` `high` `xhigh` `adaptive` | None (model default) | Extended thinking intensity |
| `theme` | theme name string | — | UI color theme |
| `context_window` | `200k`, `1m`, or integer | None (model default) | Maximum context size; `1m` requires a Claude model with extended thinking enabled |
| `agent_name` | any string | — | Display name shown in the TUI header |
| `favorite_models` | comma-separated model IDs | — | Models pinned to the top of the model picker |

### Compaction

Compaction automatically summarizes old context when the conversation approaches the token limit.

| Key | Values | Default | Description |
|---|---|---|---|
| `compaction_model` | model ID | claude-sonnet-4-6 | Model used to generate compaction summaries |

### Tool Limits

| Key | Values | Default | Description |
|---|---|---|---|
| `bash_timeout` | integer (seconds) | 30 | Default bash command timeout |
| `bash_max_timeout` | integer (seconds) | 300 | Maximum allowed bash timeout |
| `subagent_timeout` | integer (seconds) | 300 | Seconds before a subagent is cancelled |
| `api_retries` | integer | 3 | Retries on transient API errors |
| `max_tool_output` | integer (bytes) | 30000 | Max bytes captured from tool output |

### Shell Sessions

| Key | Values | Default | Description |
|---|---|---|---|
| `shell.max_sessions` | integer | 5 | Max concurrent shell sessions |
| `shell.idle_timeout` | integer (seconds) | 600 | Shell session idle timeout |
| `shell.readiness_timeout_ms` | integer (ms) | 300 | Shell readiness wait |
| `shell.max_readiness_timeout_ms` | integer (ms) | 10000 | Max shell readiness wait |
| `shell.default_rows` | integer | 24 | Default PTY rows |
| `shell.default_cols` | integer | 80 | Default PTY columns |
| `shell.readiness_strategy` | `timeout` `prompt` `hybrid` | hybrid | Strategy for detecting shell readiness |
| `shell.max_output` | integer (bytes) | 30000 | Max shell output bytes captured |

### Providers

```ini
provider.groq     = gsk_...
provider.cerebras = csk_...
provider.openai   = sk-...
provider.local.url = http://localhost:11434/v1
```

The `provider.` prefix is stripped and the remainder becomes the key in the provider map. For example, `provider.local.url` stores the value under the key `local.url`. As an alternative to storing keys here, set the corresponding environment variable (e.g. `GROQ_API_KEY`). Environment variables take precedence over config file values.

### Server

| Key | Values | Default | Description |
|---|---|---|---|
| `server.token` | string | Auto-generated | Pre-shared auth token for WebSocket clients |
| `server.allowed_origins` | comma-sep URLs | — | CORS origins |
| `server.auto_approve_confirms` | `true` / `false` | false | Skip tool confirmations (headless/agent mode) |
| `server.max_message_size` | integer (bytes) | Derived from context_window | Max inbound WebSocket message bytes |

### Keybinds

```ini
sidecar_toggle_key = F8        # toggle the sidecar panel (default: F8)
keybind.clear      = ctrl+l    # override any named action
```

Use `keybind.{action}` to remap any named action. `sidecar_toggle_key` is a dedicated shorthand for the sidecar panel toggle.

---

## Environment Variables

| Variable | Description |
|---|---|
| `ANTHROPIC_API_KEY` | API key sent directly to Anthropic; bypasses `provider.*` config |
| `SYNAPS_PROFILE` | Name of the active profile (selects `~/.synaps-cli/{profile}/config`) |
| `SYNAPS_BASE_DIR` | Override the `~/.synaps-cli` base directory entirely |
| `SYNAPS_DISABLE_PROJECT_PLUGINS` | Set to `1` to skip loading project-local plugins |
| `SYNAPS_EXTENSIONS_TRACE` | Set to `1` to enable verbose debug tracing for extensions |
| `SYNAPS_USAGE_LOG` | Set to `1` to log API usage statistics to disk |

Environment variables override their config file equivalents where both exist.

---

## Security

> **Warning:** Your config file may contain live API keys.

SynapsCLI creates `~/.synaps-cli/config` with **`0600` permissions** (owner read/write only). Verify this if you created the file manually:

```sh
chmod 600 ~/.synaps-cli/config

# Confirm
ls -la ~/.synaps-cli/config
# -rw------- 1 you you ... ~/.synaps-cli/config
```

**Never commit your config file to version control.** Add it to `.gitignore` if your home directory is tracked:

```gitignore
.synaps-cli/
```
