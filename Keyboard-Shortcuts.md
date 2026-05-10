# Keyboard Shortcuts

Complete reference for all keyboard shortcuts in the SynapsCLI TUI.

---

## Input & Submission

| Key | Action |
|-----|--------|
| `Enter` | Submit message (when not streaming) |
| `Shift+Enter` | Insert newline (multi-line input) |
| `Enter` (while streaming) | Queue message for next turn |
| `Tab` | Cycle slash command completions (when input starts with `/`) |

---

## Cancellation & Exit

| Key | Action |
|-----|--------|
| `Ctrl+C` | Cancel stream / exit if idle |
| `Esc` | Abort current stream |

---

## Cursor Movement

| Key | Action |
|-----|--------|
| `Left` / `Right` | Move cursor one character |
| `Alt+Left` / `Alt+Right` | Jump word left / right |
| `Ctrl+A` / `Home` | Jump to start of line |
| `Ctrl+E` / `End` | Jump to end of line |

---

## Editing

| Key | Action |
|-----|--------|
| `Backspace` | Delete character before cursor |
| `Ctrl+W` / `Alt+Backspace` | Delete word backward |
| `Ctrl+U` | Clear entire input line |

---

## History

| Key | Action |
|-----|--------|
| `Up` | Previous input from history |
| `Down` | Next input from history |

---

## Scrolling

| Key | Action |
|-----|--------|
| `Shift+Up` | Scroll output up (1 line) |
| `Shift+Down` | Scroll output down (1 line) |
| `Mouse scroll up` | Scroll output up (3 lines) |
| `Mouse scroll down` | Scroll output down (3 lines) |

---

## Display

| Key | Action |
|-----|--------|
| `Ctrl+O` | Toggle full tool output display |

---

## Mouse

| Action | Effect |
|--------|--------|
| Left-click + drag | Select text |
| Right-click (with selection) | Copy to clipboard |
| Right-click (no selection) | Paste from clipboard |

---

## Plugin Keybinds

Plugins can register custom keybinds in their `plugin.json`:

```json
{
  "keybinds": [
    {"key": "F5", "action": "slash_command", "command": "compact", "description": "Quick compact"},
    {"key": "C-S-r", "action": "load_skill", "skill": "rust"},
    {"key": "F9", "action": "inject_prompt", "prompt": "Review the last change"},
    {"key": "F10", "action": "run_script", "script": "check.sh"}
  ]
}
```

### Key Notation

| Prefix | Meaning |
|--------|---------|
| `C` | Ctrl |
| `A` | Alt |
| `S` | Shift |

Combine with `-`: `C-S-s` = Ctrl+Shift+S

Special keys: `F1`–`F12`, `Space`, `Tab`, `Enter`, `Esc`

### Action Types

| Action | Field | Effect |
|--------|-------|--------|
| `slash_command` | `command` | Execute a slash command |
| `load_skill` | `skill` | Load a skill into context |
| `inject_prompt` | `prompt` | Submit text as a user message |
| `run_script` | `script` | Run a script from the plugin directory |

---

## Priority Order

1. **Core binds** (Ctrl+C, Esc, Enter, etc.) — never overridable
2. **User config** (`keybind.*` in config file) — always wins over plugins
3. **Plugin binds** — lowest priority

---

## User Overrides

In `~/.synaps-cli/config`:

```
keybind.F5 = /compact              # Bind F5 to compact
keybind.F6 = disabled              # Block a plugin from using F6
sidecar_toggle_key = F8            # Sidecar panel toggle (default: F8)
```

---

## Viewing Active Keybinds

```
/keybinds
```

Shows all active bindings including plugin-registered ones.

---

## See Also

- [[Slash Commands]] — commands triggered by keybinds
- [[Extensions Overview]] — how plugins register keybinds
- [[Config Reference]] — `keybind.*` configuration
