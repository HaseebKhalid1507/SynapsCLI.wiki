# Themes

SynapsCLI ships with 18 built-in themes and supports fully custom user-defined themes.

---

## Built-in Themes

| Theme | Style |
|---|---|
| `default` | Clean dark background |
| `neon-rain` | Cyberpunk neon — pink/cyan on dark *(project signature)* |
| `amber` | Retro amber terminal |
| `phosphor` | Green phosphor CRT |
| `solarized-dark` | Solarized dark palette |
| `blood` | Deep red/crimson |
| `ocean` | Blue oceanic |
| `rose-pine` | Rose Pine palette |
| `nord` | Nord color scheme |
| `dracula` | Dracula theme |
| `monokai` | Monokai colors |
| `gruvbox` | Gruvbox palette |
| `catppuccin` | Catppuccin pastel |
| `tokyo-night` | Tokyo Night |
| `sunset` | Warm sunset gradients |
| `ice` | Cool blue/white |
| `forest` | Green woodland |
| `lavender` | Purple/lavender |

---

## Switching Themes

Three ways to change your active theme:

### In-session (instant preview)
```
/theme neon-rain
```

### Config file (persistent)
```toml
theme = neon-rain
```

### Settings modal
```
/settings → Appearance → Theme
```

> **Note:** Theme changes require a restart to fully apply. The theme is captured by long-lived render state at startup, so in-session `/theme` commands serve as previews only.

---

## Custom Themes

### File location

Place your theme file in:
```
~/.synaps-cli/themes/my-theme
```

The filename is used as-is — there is **no automatic extension appending**. Reference it in config exactly as the file is named:
```
theme = my-theme
```

If your file is named `my-theme.toml`, you must reference it as `theme = my-theme.toml`.

### Format

Theme files use the same `key = value` line format as the main config file (not TOML). Each line maps a color field name to a terminal color name or hex value. Unknown keys are silently ignored; missing keys fall back to `default` theme values.

```
# ~/.synaps-cli/themes/my-theme

# Colors accept standard terminal color names or hex strings
bg           = "#1a1b26"
border       = "#3b4261"
border_active = "#7aa2f7"
muted        = "#565f89"
user_color   = "#c0caf5"
user_bg      = "#1a1b26"
claude_label = "#9ece6a"
claude_text  = "#c0caf5"
code_fg      = "#c0caf5"
code_bg      = "#16161e"
heading_color = "#7aa2f7"
# ... additional color fields
```

### Scope

Themes apply globally across the entire TUI:

- Chat messages and role labels
- Panel borders and dividers
- Syntax highlighting in code blocks
- Status bar and input area
- Modal dialogs

---

## Tips

- Run `/theme <name>` to preview any theme without committing to a restart.
- When building extensions, test UI output against at least `default`, a light-adjacent theme (`ice`, `amber`), and a high-contrast theme (`neon-rain`, `phosphor`) to catch readability issues.
- The `neon-rain` theme (crimson base, neon pink accent) is the project's intended signature look and is used in all official screenshots.
