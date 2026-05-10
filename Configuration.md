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
context_window = 200k
agent_name = MyAgent

# Compaction
compaction = true
compaction_model = claude-sonnet-4-6
compaction_thinking = low
compaction_threshold = 150000
compaction_keep_recent = 10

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

| Key | Values | Description |
|---|---|---|
| `model` | e.g. `claude-sonnet-4-6`, `claude-opus-4-7` | Default model for new sessions |
| `thinking` | `low` `medium` `high` `xhigh` `adaptive` | Extended thinking intensity |
| `theme` | theme name string | UI color theme |
| `context_window` | `200k`, `1m` | Maximum context size; `1m` requires a Claude model with extended thinking enabled |
| `agent_name` | any string | Display name shown in the TUI header |
| `favorite_models` | comma-separated model IDs | Models pinned to the top of the model picker |

### Compaction

Compaction automatically summarizes old context when the conversation approaches the token limit.

| Key | Values | Description |
|---|---|---|
| `compaction` | `true` / `false` | Enable or disable auto-compaction |
| `compaction_model` | model ID | Model used to generate compaction summaries |
| `compaction_thinking` | `low` `medium` `high` `xhigh` `adaptive` | Thinking level used during compaction |
| `compaction_threshold` | integer (tokens) | Token count that triggers compaction |
| `compaction_keep_recent` | integer (messages) | Number of most-recent messages to preserve verbatim after compaction |

### Providers

```ini
provider.groq     = gsk_...
provider.cerebras = csk_...
provider.openai   = sk-...
```

The key suffix must match the provider's identifier used in model strings. As an alternative to storing keys here, set the corresponding environment variable (e.g. `GROQ_API_KEY`). Environment variables take precedence over config file values.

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
