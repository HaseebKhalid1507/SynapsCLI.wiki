# Extension Hooks and Permissions

Complete reference for the extension hook system and permission model.

## Permission Model

Extensions declare required permissions in their manifest. SynapsCLI validates these before spawning.

### Active Permissions

| Permission | Wire Format | Allows |
|---|---|---|
| `ToolsIntercept` | `tools.intercept` | Subscribe to `before_tool_call` and `after_tool_call` |
| `ToolsTransformOutput` | `tools.transform_output` | Rewrite tool **output** via `after_tool_call` → `replace`. Required _in addition to_ `tools.intercept` — subscribing/observing is a weaker capability than silently rewriting what the model reads, so the two gates are intentionally separate |
| `LlmContent` | `privacy.llm_content` | Subscribe to `before_message`, `on_message_complete`, `on_compaction`; receive message content |
| `SessionLifecycle` | `session.lifecycle` | Subscribe to `on_session_start` and `on_session_end` |
| `ToolsRegister` | `tools.register` | Register extension-provided tools during initialization |
| `ProvidersRegister` | `providers.register` | Register provider metadata (routing not wired yet) |
| `MemoryRead` | `memory.read` | Read from local memory store via `memory.query` |
| `MemoryWrite` | `memory.write` | Append to local memory store via `memory.append` |
| `ConfigWrite` | `config.write` | Read/write plugin-namespaced config |
| `ConfigSubscribe` | `config.subscribe` | Subscribe to hot-reload notifications for plugin config |
| `AudioInput` | `audio.input` | Capture audio from input devices |
| `AudioOutput` | `audio.output` | Produce audio through output devices |

### Reserved Permissions (Cannot Use Yet)

| Permission | Wire Format | Reserved For |
|---|---|---|
| `ToolsOverride` | `tools.override` | Replacing or wrapping built-in tool implementations |

Declaring a reserved permission fails validation immediately.

## Hook Catalog

| Hook | Permission | Tool Filter | Allowed Actions |
|------|-----------|-------------|-----------------|
| `before_tool_call` | `tools.intercept` | ✓ | continue, block, confirm, modify |
| `after_tool_call` | `tools.intercept` | ✓ | continue, **replace** |
| `before_message` | `privacy.llm_content` | ✗ | continue, inject |
| `on_message_complete` | `privacy.llm_content` | ✗ | continue |
| `on_compaction` | `privacy.llm_content` | ✗ | continue |
| `on_session_start` | `session.lifecycle` | ✗ | continue |
| `on_session_end` | `session.lifecycle` | ✗ | continue |

## Hook Subscription in Manifest

All tool calls:
```json
{ "hook": "before_tool_call" }
```

Specific tool only:
```json
{ "hook": "before_tool_call", "tool": "bash" }
```

The `tool` filter is only supported on `before_tool_call` and `after_tool_call`.

## Response Actions

### `continue`
Let the event proceed normally. Works on all hooks.

### `block` (before_tool_call only)
Prevent the tool from executing:
```json
{"action": "block", "reason": "Command contains rm -rf /"}
```
The reason is surfaced to the AI.

### `confirm` (before_tool_call only)
Require user approval:
```json
{"action": "confirm", "message": "This will delete files. Proceed?"}
```
In TUI: prompts the user. In headless/non-interactive: blocks the call.

### `modify` (before_tool_call only)
Replace the tool input:
```json
{"action": "modify", "input": {"command": "ls -la --color=never"}}
```
First modifier wins (stops the handler chain).

### `replace` (after_tool_call only) — _v0.5.0_

Rewrite the tool **output** after execution, before it enters conversation history. Use this for compression, redaction, or summarization.

```json
{"action": "replace", "output": "compressed or redacted tool output"}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `output` | string | yes | Replacement string; clamped to 1 MiB |

**Two-key permission gate.** `replace` requires both `tools.intercept` (to subscribe to `after_tool_call`) **and** `tools.transform_output` (to be allowed to rewrite the output). A `replace` returned by an extension that holds only `tools.intercept` is silently ignored and the original output is preserved. Both permissions must appear in `extension.permissions`:

```json
"permissions": ["tools.intercept", "tools.transform_output"]
```

**Compress-then-truncate ordering.** `replace` fires _before_ the `max_tool_output` context-budget truncation. The extension sees the full buffered output (up to 256 KB — `max_tool_buffer`), decides what to keep, and then the runtime applies the final context cap to whatever the extension returns. This means a compression extension reduces what hits the cap, not what survives after it.

**First-wins chain.** The first handler to return `replace` stops the chain — later extensions are skipped. This mirrors the `modify` behavior on `before_tool_call`.

**Fail-safe.** A malformed `replace` (missing or non-string `output`), a crashed handler, or a timed-out handler all leave the original output untouched. A misbehaving extension can never silently drop tool output.

**Audit trail.** Every successful `replace` is recorded to `extensions/intercept.jsonl` (metadata only: extension id, hook kind, tool name, observed byte count, replacement byte count — never content).

**`is_error` flag.** Replacing the content of a failed tool call does **not** clear the `is_error` flag on that tool result.

### `inject` (before_message only)
Prepend context before the message reaches the LLM:
```json
{"action": "inject", "content": "Current git branch: main\nTime: 2026-05-10T13:00:00Z"}
```
Multiple extensions can inject — all content is accumulated.

## Handler Chain Behavior

- `block`, `confirm`, and `modify` **stop the chain** — no further extensions are called
- `replace` **stops the chain** on `after_tool_call` — first transform wins
- Extensions fire in registration order (plugin load order)
- Put security policy extensions earlier in load order
- `continue` and `inject` do NOT stop the chain

## Hook Event Params

The `hook.handle` request delivers:
```json
{
  "kind": "before_tool_call",
  "tool_name": "bash",
  "tool_runtime_name": "bash",
  "tool_input": {"command": "rm -rf /tmp/test"},
  "tool_output": null,
  "message": null,
  "session_id": "uuid",
  "transcript": null,
  "data": null
}
```

| Hook | Populated Fields |
|------|-----------------|
| `after_tool_call` | `tool_output` — execution result; **size-limited preview**: up to 256 KB (`MAX_HOOK_OUTPUT = 256 * 1024`, matching `max_tool_buffer`) plus a `…[truncated, N total bytes]` marker when the output is larger |
| `before_message` | `message` — user message content |
| `on_message_complete` | `message` — assistant text; `data` includes `content_block_count`, `has_tool_use` |
| `on_compaction` | `message` — summary text; `data` includes `old_session_id`, `new_session_id`, `message_count`, `source` |
| `on_session_end` | `transcript` — full conversation |

### `tool_runtime_name`

Every hook event includes a `tool_runtime_name` field alongside `tool_name`. `tool_name` is the API-safe name (sanitized for the LLM); `tool_runtime_name` is the original name as registered by the runtime, before any API sanitization. Extension manifests use runtime names in `tool` filter fields.

## Best Practices

1. **Minimum permissions** — only request what you need
2. **Fast responses** — slow extensions add latency to every operation
3. **Fail gracefully** — the runtime fails open on crash/timeout
4. **Security first** — put policy extensions before modifier extensions in load order
5. **Log to stderr** — stdout is protocol-only
