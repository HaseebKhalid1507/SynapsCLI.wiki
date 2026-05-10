# Slash Commands

Slash commands are the primary control interface inside a SynapsCLI TUI session. Type any command at the input prompt and press Enter.

---

## Available Commands

| Command | Description |
|---|---|
| `/clear` | Clear the current conversation display |
| `/compact` | Summarize conversation history and start a new session with that summary as context |
| `/chain [name]` | Create or update a named chain bookmark for session continuity |
| `/model [id]` | Switch the active model immediately |
| `/models` | Open the interactive model picker |
| `/system [prompt\|file]` | View or set the system prompt |
| `/thinking [level]` | Set thinking depth: `low` `medium` `high` `xhigh` `adaptive` |
| `/sessions` | List recent sessions |
| `/resume` | Resume a previous session |
| `/saveas [name]` | Name the current session for easy resumption |
| `/theme [name]` | Switch UI theme |
| `/settings` | Open the settings modal |
| `/plugins` | Open the plugin management modal |
| `/extensions` | List loaded extensions |
| `/status` | Show account usage and token counts |
| `/ping` | Parallel latency check across all configured providers |
| `/keybinds` | Show active keybindings |
| `/sidecar` | Toggle the sidecar panel |
| `/gamba` | 🎰 |
| `/quit` or `/exit` | Exit SynapsCLI |
| `/help` | Show available commands |

---

## Streaming Commands

Most commands require the current AI response to finish streaming before they execute. The following commands work **during an active stream**:

- `/gamba`
- `/theme`
- `/quit` / `/exit`

---

## Command Details

### `/model`

Switches the active model. Takes effect for the next message sent.

```
/model claude-opus-4-7                   # Anthropic Opus
/model groq/llama-3.3-70b-versatile     # Groq provider
/model nvidia/meta/llama-3.3-70b        # NVIDIA (nested slash in model ID)
```

### `/thinking`

Controls reasoning depth for models that support extended thinking.

```
/thinking low        # Minimal reasoning overhead
/thinking medium
/thinking high
/thinking xhigh      # Maximum reasoning depth
/thinking adaptive   # Let the model decide
```

### `/compact`

Summarizes the full conversation and opens a fresh session with the summary injected as context. If a `/chain` bookmark exists for this session, it auto-advances to the new session ID.

### `/chain`

Assigns a stable name that persists across compaction boundaries.

```
/chain my-project    # Create or update bookmark named "my-project"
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
/system                               # View the current system prompt
/system You are a Rust expert         # Set an inline system prompt
/system ./prompts/rust-expert.md      # Load a system prompt from a file
```

### `/settings`

Opens an interactive modal covering:

- Model selection
- Thinking level
- Theme
- Context window size
- Additional options

**Navigation:** Arrow keys to move · Enter to select · Esc to close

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
