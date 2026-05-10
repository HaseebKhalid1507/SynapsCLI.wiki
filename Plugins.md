# Plugins

Plugins are the package format for extending SynapsCLI. A plugin is a directory with a manifest (`plugin.json`) that can provide any combination of: extensions, skills, agents, keybinds, commands, sidecars, and settings.

---

## Plugin vs Extension vs Skill

These three concepts are often confused:

| Concept | What it is | Where it lives |
|---|---|---|
| **Plugin** | A package/container with a manifest | `~/.synaps-cli/plugins/{name}/` |
| **Extension** | A hook process (JSON-RPC over stdio) that intercepts runtime events | Declared in `plugin.json` under `extension: {}` |
| **Skill** | Behavioral markdown guidelines loaded via `load_skill` | `~/.synaps-cli/skills/{name}/` OR `~/.synaps-cli/plugins/{name}/skills/` |

Key distinctions:

- Not all plugins have extensions — a plugin can exist solely to provide skills, commands, or keybinds.
- Skills can exist standalone **without** being part of a plugin.
- Extensions **always** live inside a plugin; they require a `plugin.json` manifest.

---

## Plugin Directory Structure

**Global plugins:**
```
~/.synaps-cli/plugins/
  my-plugin/
    .synaps-plugin/
      plugin.json              # Manifest (required)
    main.py                    # Extension process (if extension declared)
    skills/
      my-skill/
        SKILL.md               # Skill provided by this plugin
        agents/
          specialist.md        # Agent provided by this plugin
```

**Project-local plugins:**
```
./.synaps/plugins/
  project-policy/
    .synaps-plugin/
      plugin.json
    index.js
```

---

## The Manifest (`plugin.json`)

A full manifest showing all available capabilities:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Example plugin with everything",

  "extension": {
    "command": "python3",
    "args": ["main.py"],
    "permissions": ["tools.intercept"],
    "hooks": [
      { "hook": "before_tool_call", "tool": "bash" }
    ]
  },

  "keybinds": [
    { "key": "F5", "action": "slash_command", "command": "compact" }
  ],

  "commands": [
    { "name": "my-command", "description": "Do something", "interactive": true }
  ],

  "provides": {
    "sidecar": {
      "command": "bin/my-sidecar",
      "protocol_version": 1
    }
  },

  "settings": {
    "category": [
      {
        "id": "my-plugin",
        "label": "My Plugin Settings",
        "fields": [
          { "key": "api_key", "label": "API Key", "editor": "text" }
        ]
      }
    ]
  }
}
```

All fields except `name` are optional. A minimal plugin:

```json
{
  "name": "just-a-keybind",
  "keybinds": [
    { "key": "F5", "action": "slash_command", "command": "compact" }
  ]
}
```

---

## What a Plugin Can Provide

| Capability | Manifest field | Purpose |
|---|---|---|
| **Extension** | `extension` | Hook process that intercepts tool calls, messages, and sessions |
| **Keybinds** | `keybinds` | Custom keyboard shortcuts |
| **Commands** | `commands` | Slash commands (shell, tool-invoke, skill-prompt, or interactive) |
| **Skills** | `skills/` directory | Behavioral guidelines loaded via `load_skill` |
| **Agents** | `skills/*/agents/` directory | Named agents accessible via `plugin:agent` syntax |
| **Sidecar** | `provides.sidecar` | Long-running companion process |
| **Settings** | `settings` | Custom categories in the `/settings` modal |
| **Help** | `help` | Help entries shown in `/help` |

---

## Installing Plugins

```bash
# From a git repository
git clone https://github.com/example/my-plugin ~/.synaps-cli/plugins/my-plugin

# Manual install
mkdir -p ~/.synaps-cli/plugins/my-plugin/.synaps-plugin
# then create plugin.json inside .synaps-plugin/
```

SynapsCLI scans plugin directories on startup. Any directory containing a valid `.synaps-plugin/plugin.json` is loaded automatically.

---

## Plugin Discovery

Plugins are discovered from four roots, in priority order:

| Priority | Path | Scope |
|---|---|---|
| 1 | `.synaps-cli/plugins/` | Project-local plugins |
| 2 | `.synaps-cli/skills/` | Project-local standalone skills |
| 3 | `~/.synaps-cli/plugins/` | Global plugins |
| 4 | `~/.synaps-cli/skills/` | Global standalone skills |

Project-local plugins override global plugins with the same name.

---

## Managing Plugins

```
/plugins                    # Plugin management modal in TUI
/extensions                 # View loaded extensions (hook processes)
/extensions trust list      # Trust status of extension hooks
```

---

## Disabling Plugins

| What to disable | How |
|---|---|
| All extension hook processes | `--no-extensions` flag |
| All project-local plugins | `SYNAPS_DISABLE_PROJECT_PLUGINS=1` |
| A specific plugin | `disabled_plugins = my-plugin` in config |
| A specific skill | `disabled_skills = my-skill` in config |

> **Note:** `--no-extensions` disables extension **hook processes** only. Plugin-provided keybinds, commands, and skills still load normally.

---

## Plugin-Provided Agents

Plugins can ship agents. Reference them using namespaced syntax:

```
subagent(agent: "my-plugin:specialist", task: "...")
```

Resolution path: `~/.synaps-cli/plugins/{plugin}/skills/*/agents/{agent}.md`

---

## Plugin-Provided Commands

Plugins register slash commands via the `commands` array in `plugin.json`:

```json
{
  "commands": [
    { "name": "deploy", "description": "Deploy to staging", "command": "bash", "args": ["deploy.sh"] },
    { "name": "lint",   "description": "Run linter", "interactive": true }
  ]
}
```

Interactive commands are routed to the extension process via JSON-RPC `command.invoke`.

---

## Compatibility

SynapsCLI recognizes both `.synaps-plugin/` and `.claude-plugin/` as valid manifest directories. Plugins written for Claude Code typically work without modification.

---

## See Also

- [[Extensions Overview]] — the hook system specifically
- [[Writing an Extension]] — tutorial for building extension hooks
- [[Skills]] — behavioral guideline system
- [[Named Agents]] — agent dispatch including plugin-namespaced agents
- [[Keyboard Shortcuts]] — keybind system including plugin keybinds
