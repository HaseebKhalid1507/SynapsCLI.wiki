# RPC Protocol

Line-delimited JSON-RPC over stdin/stdout. Designed for programmatic integrations where SynapsCLI runs as a managed child process.

## Starting

```bash
synaps rpc
```

stdout is reserved exclusively for protocol messages. All logging goes to stderr.

---

## Handshake

Immediately on startup the child emits a `ready` event:

```json
{"type":"ready","session_id":"<uuid>","model":"<model-id>","protocol_version":1}
```

> **The parent MUST verify `protocol_version == 1` before sending any commands.** Reject and terminate the child if the version does not match.

---

## Framing

| Property | Value |
|----------|-------|
| Encoding | UTF-8 |
| Format | NDJSON — one JSON object per line, terminated by `\n` |
| Max inbound frame | 1 MiB |
| stdout | Protocol-only — no log output |

---

## Commands — Parent → Child

Each command carries a caller-assigned `id` (string) used to correlate responses. The `shutdown` command has no `id`. The `tools_list` command accepts an optional `id`.

| Type | Fields | Description |
|------|--------|-------------|
| `prompt` | `id`, `message`, `attachments?` | Send a user message and begin a turn |
| `follow_up` | `id`, `message` | Continue an existing conversation |
| `compact` | `id` | Compress conversation history |
| `new_session` | `id` | Discard current session and start fresh |
| `get_messages` | `id` | Retrieve full message history |
| `set_model` | `id`, `model` | Switch the active model |
| `get_available_models` | `id` | List all available models |
| `abort` | `id` | Cancel the current in-flight stream |
| `get_session_stats` | `id` | Retrieve token and cost usage |
| `get_state` | `id` | Return current agent state |
| `tools_list` | `id?` | Enumerate all tools registered in this session |
| `shutdown` | — | Flush state to disk and exit cleanly |

### Example — sending a prompt

```json
{"type":"prompt","id":"req-1","message":"Summarize this file","attachments":[{"path":"/abs/path/notes.txt","name":"notes.txt","mime":"text/plain"}]}
```

---

## Events — Child → Parent

The child emits a stream of events during and between turns. Command replies are also delivered as events, correlated by `id`.

| Type | Key Fields | Description |
|------|------------|-------------|
| `ready` | `session_id`, `model`, `protocol_version` | Startup handshake (see above) |
| `message_update` | `event` | Streaming text delta during generation |
| `subagent_start` | `subagent_id`, `agent_name`, `task_preview` | Subagent spawned |
| `subagent_update` | `subagent_id`, `agent_name`, `status` | Subagent progress update |
| `subagent_done` | `subagent_id`, `agent_name`, `result_preview`, `duration_secs` | Subagent finished |
| `agent_end` | `usage` | Turn complete; includes token and cost usage |
| `response` | `id`, `command`, ... | Direct reply to a command |
| `error` | `id?`, `message` | Protocol or runtime error |

### Example — streaming turn

```
{"type":"message_update","event":{"type":"text_delta","delta":"Here is "}}
{"type":"message_update","event":{"type":"text_delta","delta":"the summary."}}
{"type":"agent_end","usage":{"input_tokens":412,"output_tokens":38,"cache_read_input_tokens":0,"cache_creation_input_tokens":0}}
```

The `usage` object may also carry optional `cache_creation_5m` /
`cache_creation_1h` fields (the cache-write split by TTL; omitted entirely
when unknown). Source of truth: `crates/agent-core/src/core/rpc_protocol.rs` — `TurnUsage`.

### Example — command response

```json
{"type":"response","id":"req-1","command":"get_session_stats","input_tokens":1200,"output_tokens":640,"cost":0.0094,"message_count":12,"model":"claude-opus-4-5","session_id":"<uuid>"}
```

---

## Error Handling

Errors include an optional `id` to indicate which command triggered them.

```json
{"type":"error","id":"req-1","message":"Model not available: gpt-5"}
```

An error without an `id` signals a protocol-level or unexpected runtime fault.

---

## Use Cases

| Use Case | Notes |
|----------|-------|
| **Slack bot bridge** | Spawn one `synaps rpc` process per conversation thread |
| **Discord bot integration** | Manage child lifecycle per server or channel |
| **Custom automation pipelines** | Drive the agent programmatically from any language |
