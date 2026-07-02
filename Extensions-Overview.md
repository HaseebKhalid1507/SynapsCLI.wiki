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
| **Replace** | Rewrite tool _output_ before it enters conversation history (compression, redaction, summarization); requires `tools.transform_output` in addition to `tools.intercept` |
| **Inject** | Prepend context into the system prompt before each LLM request |

---

## How They Work

1. SynapsCLI scans plugin directories on startup.
2. Valid plugins — those containing `.synaps-plugin/plugin.json` — are loaded. For each plugin whose manifest includes an `extension:{}` block, the runtime spawns that extension as a subprocess.
3. Communication happens over stdio using **JSON-RPC 2.0** (LSP-style framing).
4. Extensions declare which hooks they want via their manifest.
5. When a hook fires, the runtime calls the extension and waits for a response.
6. If an extension crashes, the runtime **fails open** — the event proceeds normally.

Extension loading, the hook bus, and permission enforcement live in `crates/agent-engine/src/extensions/` (`synaps-engine` crate).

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
- The **plugin** is the package directory containing `plugin.json`. An **extension** is a subprocess declared in the optional `extension:{}` field — plugins that only provide skills, keybinds, or commands do not need one.
- Set `SYNAPS_DISABLE_PROJECT_PLUGINS=1` to disable project-local discovery entirely.

---

## The Manifest (`plugin.json`)

Every plugin requires a `plugin.json` manifest inside `.synaps-plugin/`. The `extension:{}` block within that manifest is **optional** — only include it if your plugin needs to hook into runtime events as a subprocess.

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
| `name` | ✅ | Unique plugin identifier |
| `version` | ✅ | Semver string |
| `description` | — | Human-readable summary |
| `extension.command` | ✅ | Executable used to spawn the process |
| `extension.args` | — | Arguments passed to the command |
| `extension.permissions` | ✅ | Capabilities the extension requires |
| `extension.hooks` | ✅ | Hook subscriptions |

---

## Installing Plugins

```bash
# Clone a plugin from a git repository
git clone https://github.com/example/my-extension ~/.synaps-cli/plugins/my-extension

# Manually scaffold a plugin
mkdir -p ~/.synaps-cli/plugins/my-extension/.synaps-plugin
# Then create plugin.json (required) and, if providing hooks, your extension entry point
```

---

## Managing Extensions

| Command | Action |
|---|---|
| `/extensions` | List all loaded extensions in the TUI |
| `/plugins` | Open the plugin management modal |

To disable extension hook processes at startup (skills, commands, and keybinds from plugins are still loaded):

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

### Active

| Permission | Wire Format | Grants Access To |
|---|---|---|
| `ToolsIntercept` | `tools.intercept` | `before_tool_call`, `after_tool_call` hooks (observe, block, confirm, modify input) |
| `ToolsTransformOutput` | `tools.transform_output` | Rewrite tool **output** via `after_tool_call` → `replace`; required _in addition to_ `tools.intercept` |
| `LlmContent` | `privacy.llm_content` | Message content; `before_message`, `on_message_complete`, `on_compaction` hooks |
| `SessionLifecycle` | `session.lifecycle` | `on_session_start`, `on_session_end` hooks |
| `ToolsRegister` | `tools.register` | Registering custom tools during initialization |
| `ProvidersRegister` | `providers.register` | Registering provider metadata _(routing not yet wired)_ |
| `MemoryRead` | `memory.read` | Read from local memory store via `memory.query` |
| `MemoryWrite` | `memory.write` | Append to local memory store via `memory.append` |
| `ConfigWrite` | `config.write` | Read/write plugin-namespaced config |
| `ConfigSubscribe` | `config.subscribe` | Subscribe to hot-reload notifications for plugin config |
| `AudioInput` | `audio.input` | Capture audio from input devices |
| `AudioOutput` | `audio.output` | Produce audio through output devices |

### Reserved (Cannot Use Yet)

| Permission | Wire Format | Reserved For |
|---|---|---|
| `ToolsOverride` | `tools.override` | Replacing or wrapping built-in tool implementations |

---

## Use Cases

- **Bash policy enforcement** — block dangerous commands (`rm -rf /`, credential exfiltration, etc.)
- **Audit logging** — record all tool calls for compliance or replay
- **Output compression** — rewrite large tool output before it enters history so more context fits in the window
- **Output redaction** — strip secrets or PII from tool output before the model sees it
- **Context injection** — prepend timestamp, git branch, or system state before each message
- **Cost control** — block expensive operations after a budget threshold is reached
- **Security scanning** — inspect file writes for secrets or sensitive patterns
- **Custom tools** — register domain-specific tools via the extension protocol

---

## Next Steps

See [[Writing an Extension]] for a complete step-by-step tutorial, including a working example in Python and JavaScript.
