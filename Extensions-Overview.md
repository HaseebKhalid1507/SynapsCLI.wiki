# Extensions Overview

Extensions are external processes that hook into SynapsCLI's runtime to observe, intercept, and modify behavior — no changes to core source code required.

---

## What Extensions Can Do

| Capability | Description |
|---|---|
| **Observe** | Log, audit, or monitor tool calls and messages |
| **Block** | Prevent a tool call from proceeding (e.g., bash policy enforcement) |
| **Confirm** | Require explicit user approval before a tool call executes |
| **Modify** | Replace tool input before execution (e.g., sanitize paths) |
| **Inject** | Prepend context into the system prompt before each LLM request |

---

## How They Work

1. SynapsCLI scans plugin directories on startup.
2. Valid extensions — those containing `.synaps-plugin/plugin.json` — are spawned as subprocesses.
3. Communication happens over stdio using **JSON-RPC 2.0** (LSP-style framing).
4. Extensions declare which hooks they want via their manifest.
5. When a hook fires, the runtime calls the extension and waits for a response.
6. If an extension crashes, the runtime **fails open** — the event proceeds normally.

---

## Plugin Directory Structure

```
~/.synaps-cli/plugins/          # User plugins (global)
  my-extension/
    .synaps-plugin/
      plugin.json               # Manifest (required)
    main.py                     # Extension process

./.synaps/plugins/              # Project-local plugins
  project-policy/
    .synaps-plugin/
      plugin.json
    index.js
```

- **Project-local plugins override user plugins** with the same name.
- Set `SYNAPS_DISABLE_PROJECT_PLUGINS=1` to disable project-local discovery entirely.

---

## The Manifest (`plugin.json`)

Every extension requires a `plugin.json` manifest inside `.synaps-plugin/`.

```json
{
  "name": "my-extension",
  "version": "0.1.0",
  "description": "Audit all bash commands",
  "extension": {
    "command": "python3",
    "args": ["main.py"],
    "permissions": ["tools.intercept"],
    "hooks": [
      { "hook": "before_tool_call", "tool": "bash" }
    ]
  }
}
```

| Field | Required | Description |
|---|---|---|
| `name` | ✅ | Unique extension identifier |
| `version` | ✅ | Semver string |
| `description` | — | Human-readable summary |
| `extension.command` | ✅ | Executable used to spawn the process |
| `extension.args` | — | Arguments passed to the command |
| `extension.permissions` | ✅ | Capabilities the extension requires |
| `extension.hooks` | ✅ | Hook subscriptions |

---

## Installing Extensions

```bash
# From a git repository
git clone https://github.com/example/my-extension ~/.synaps-cli/plugins/my-extension

# Manually
mkdir -p ~/.synaps-cli/plugins/my-extension/.synaps-plugin
# Then create plugin.json and your extension entry point
```

---

## Managing Extensions

| Command | Action |
|---|---|
| `/extensions` | List all loaded extensions in the TUI |
| `/plugins` | Open the plugin management modal |

To disable extensions at startup:

```bash
synaps --no-extensions
```

To disable only project-local plugins:

```bash
SYNAPS_DISABLE_PROJECT_PLUGINS=1 synaps
```

---

## Safety Model

- **Fail open** — a crashed extension never blocks your session.
- **Auto-restart** — up to 3 restart attempts on transport failure.
- **Permission validation** — permissions are checked before the subprocess is spawned.
- **Reserved permissions rejected** — guards against conflicts with future built-in capabilities.
- **Stderr capture** — extension stderr is captured and available for debug tracing.

---

## Available Permissions

| Permission | Grants Access To |
|---|---|
| `tools.intercept` | `before_tool_call`, `after_tool_call` hooks |
| `privacy.llm_content` | Message content; `before_message`, `on_message_complete`, `on_compaction` hooks |
| `session.lifecycle` | `on_session_start`, `on_session_end` hooks |
| `tools.register` | Registering custom tools during initialization |
| `providers.register` | Registering provider metadata _(routing not yet wired)_ |

---

## Use Cases

- **Bash policy enforcement** — block dangerous commands (`rm -rf /`, credential exfiltration, etc.)
- **Audit logging** — record all tool calls for compliance or replay
- **Context injection** — prepend timestamp, git branch, or system state before each message
- **Cost control** — block expensive operations after a budget threshold is reached
- **Security scanning** — inspect file writes for secrets or sensitive patterns
- **Custom tools** — register domain-specific tools via the extension protocol

---

## Next Steps

See [[Writing an Extension]] for a complete step-by-step tutorial, including a working example in Python and JavaScript.
