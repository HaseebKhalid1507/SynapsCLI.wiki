# Slash Commands

Slash commands are the primary control interface inside a SynapsCLI TUI session. Type any command at the input prompt and press Enter.

---

## Available Commands

| Command | Description |
|---|---|
| `/clear` | Clear the current conversation display and start a new session |
| `/compact [instructions]` | Summarize conversation history and start a new session with that summary as context; optional custom instructions for the compaction summary |
| `/context [200k\|1m\|auto]` | Show or set the active context window size; persists to config |
| `/chain [subcommand]` | Show compaction chain history, or manage named chain bookmarks with subcommands |
| `/chain name <name>` | Create or update a named chain bookmark |
| `/chain list` | List all named chains (alias: `/chain ls`) |
| `/chain unname <name>` | Delete a named chain bookmark (alias: `/chain rm <name>`) |
| `/model [id]` | Switch the active model; persists to config when an ID is given. No argument opens the interactive model picker |
| `/models` | Alias for `/model` with no argument — opens the interactive model picker |
| `/system [prompt\|save\|show]` | View (`show`), set (inline string), or save (`save`) the system prompt |
| `/thinking [level]` | Set thinking depth: `low` `medium` `high` `xhigh` `adaptive`; persists to config |
| `/sessions` | List recent sessions |
| `/resume <name_or_id>` | Resume a previous session by name, chain, or partial ID |
| `/saveas [name]` | Name the current session for easy resumption (no arg clears the name) |
| `/theme [name]` | Switch UI theme immediately (also persists to config) |
| `/settings` | Open the settings modal |
| `/plugins` | Open the plugin management modal |
| `/plugins reload` | Force-reload all plugins without restarting |
| `/extensions` | Extension diagnostics — health, config, trust, audit, memory (use subcommands) |
| `/extensions status` | Show extension health/diagnostics (alias for bare `/extensions`) |
| `/extensions config [id]` | Show extension config diagnostics |
| `/extensions trust list` | List trust states for all extensions |
| `/extensions trust enable <id>` | Enable an extension |
| `/extensions trust disable <id> [reason]` | Disable an extension |
| `/extensions audit [N]` | Show last N audit log entries |
| `/extensions memory namespaces` | List memory namespaces |
| `/extensions memory recent <ns> [N]` | Show recent memory records in a namespace |
| `/stats` | Show per-session token and cost receipt with cache breakdown |
| `/status` | Show account usage and token counts |
| `/ping` | Parallel latency check across all configured providers |
| `/keybinds` | Show active plugin and user keybindings |
| `/sidecar` | Toggle the sidecar panel (alias: `/sidecar toggle`) |
| `/sidecar status` | Show sidecar subsystem status |
| `/sidecar <plugin-id> toggle` | Toggle a specific plugin's sidecar panel |
| `/sidecar <plugin-id> status` | Show a specific plugin's sidecar status |
| `/gamba` | 🎰 |
| `/quit` or `/exit` | Exit SynapsCLI |
| `/help` | Show available commands |
| `/help find [query]` | Searchable help lightbox |
| `/help <topic>` | Show a specific help topic |

---

## Streaming Commands

Most commands require the current AI response to finish streaming before they execute. The following commands work **during an active stream**:

- `/gamba`
- `/theme`
- `/quit` / `/exit`

---

## Command Details

### `/model`

Switches the active model and **persists the change to config** — the next session starts with the same model. Takes effect for the next message sent.

```
/model claude-opus-4-7                   # Anthropic Opus
/model groq/llama-3.3-70b-versatile     # Groq provider
/model nvidia/meta/llama-3.3-70b        # NVIDIA (nested slash in model ID)
```

With no argument, opens the interactive model picker (same as `/models`).

### `/thinking`

Controls reasoning depth for models that support extended thinking. **Persists to config.**

```
/thinking low        # Minimal reasoning overhead
/thinking medium
/thinking high
/thinking xhigh      # Maximum reasoning depth
/thinking adaptive   # Let the model decide
```

With no argument, shows the current thinking level and budget.

### `/context`

Inspects or sets the active context window size. **Persists to config.**

```
/context           # Show current context window size
/context 200k      # 200 K-token window (default)
/context 1m        # 1 M-token window (supported Claude models only)
/context auto      # Let the model decide
```

### `/compact`

Summarizes the full conversation and opens a fresh session with the summary injected as context. An optional `instructions` argument customises the compaction summary. If a `/chain` bookmark exists for this session, it auto-advances to the new session ID.

```
/compact
/compact Focus on the architectural decisions we made
```

### `/chain`

With no arguments, shows the compaction chain history for the current session. Use subcommands to manage named chain bookmarks that persist across compaction boundaries.

```
/chain                        # Show compaction chain history
/chain name my-project        # Create or update bookmark named "my-project"
/chain list                   # List all named chains (alias: ls)
/chain unname my-project      # Delete a named chain bookmark (alias: rm)
```

Resume from the CLI with:

```sh
synaps --continue my-project
```

### `/saveas`

Names the current session without compacting it.

```
/saveas my-project
```

Resume later with:

```sh
synaps --continue my-project
```

### `/system`

```
/system                               # Show usage hint
/system show                          # View the current system prompt
/system You are a Rust expert         # Set an inline system prompt (literal string)
/system save                          # Save the current system prompt to ~/.synaps-cli/system_prompt
```

> **Note:** At runtime `/system` only accepts a literal string — it does **not** load files. To load a system prompt from a file, pass it at startup: `synaps -s ./prompts/rust-expert.md`.

### `/settings`

Opens an interactive modal covering:

- Model selection
- Thinking level
- Theme
- Context window size
- Additional options

**Navigation:** Arrow keys to move · Enter to select · Esc to close

### `/stats`

Prints a per-session token and cost receipt, broken down by input, output, cache reads, and cache writes.

```
/stats
```

### `/ping`

Fires test requests to all configured providers in parallel and displays latency results. Useful for picking the fastest available endpoint before a long session.

---

## Plugin and Skill Commands

Installed plugins and skills can register additional slash commands. These appear alongside built-in commands in tab-completion.

Plugin-registered commands can also be bound to keys:

```json
{
  "keybinds": [
    { "key": "F5", "action": "slash_command", "command": "compact" }
  ]
}
```

---

## Tab Completion

Type `/` and press **Tab** to cycle through all available commands. The completion registry includes:

1. Built-in commands (listed above)
2. Commands registered by loaded plugins
3. Commands provided by loaded skills

---

*See also: [Keybindings](Keybindings) · [Plugins](Plugins) · [Themes](Themes) · [Session Management](Session-Management)*
