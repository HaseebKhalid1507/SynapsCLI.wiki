# WebSocket Server

SynapsCLI's WebSocket server mode exposes the agent as a persistent API, enabling external tools and UIs to connect over a long-lived, bidirectional channel.

## Starting the Server

```bash
synaps server
```

The server binds to `127.0.0.1` (loopback only) on port `3145` by default. On each new connection the server sends a `system` message such as `"client connected (N total)"` — there is no `ready` event.

---

## Security

Four independent layers of protection are applied to every connection.

### Token Authentication

An auth token is auto-generated at boot if one is not configured. All clients must supply it via one of two methods:

| Method | Example |
|--------|---------|
| Query parameter | `ws://127.0.0.1:3145/ws?token=YOUR_TOKEN` |
| HTTP header | `Authorization: Bearer YOUR_TOKEN` |

To pin a token across restarts, set it in config:

```
server.token = your-secret-token
```

### Origin Validation

Restrict which origins may connect:

```
server.allowed_origins = http://localhost:3000,https://myapp.com
```

When left empty, only localhost origins are permitted.

### Message Size Cap

Inbound frames are capped to prevent memory exhaustion from oversized payloads. Configurable via the server config block.

### Auto-Approve Mode

Skip tool-call confirmation prompts for trusted integrations:

```
server.auto_approve_confirms = true
```

> **Warning:** Only enable this for integrations where you control all message input.

---

## Connecting

```javascript
const ws = new WebSocket('ws://127.0.0.1:3145/ws?token=YOUR_TOKEN');

ws.onopen = () => {
  // Server sends a `system` message: "client connected (N total)"
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  // Dispatch on data.type to handle streaming events
};
```

---

## Protocol

All messages are JSON objects with a `"type"` discriminant field. The WebSocket and RPC transports use **different protocols** — do not assume the shapes are identical.

A health check endpoint is also available over plain HTTP:

```
GET /health   →  200 "ok"
```

### Messages — Client → Server

| Type | Fields | Description |
|------|--------|-------------|
| `message` | `content` (string) | Send user text to the conversation |
| `command` | `name` (string), `args` (string) | Execute a slash command |
| `cancel` | — | Cancel the current streaming response |
| `status` | — | Request current session stats |
| `history` | — | Request full message history (useful for late-joining clients) |

### Events — Server → Client

| Type | Fields | Description |
|------|--------|-------------|
| `thinking` | `content` | Thinking content delta (streamed incrementally) |
| `text` | `content` | Assistant text delta (streamed incrementally) |
| `tool_use_start` | `tool_name` | A tool invocation is starting; JSON args will follow as deltas |
| `tool_use_delta` | *(bare string)* | Streaming chunk of the tool's JSON arguments |
| `tool_use` | `tool_name`, `tool_id`, `input` | Complete tool use block (JSON args finished) |
| `tool_result` | `tool_id`, `result` | Tool execution result |
| `tool_result_delta` | `tool_id`, `delta` | Streaming chunk of a tool result |
| `usage` | `input_tokens`, `output_tokens` | Token usage update for the turn |
| `done` | — | Turn complete; streaming has ended |
| `error` | `message` | Error message |
| `system` | `message` | System notification (e.g. `"client connected (2 total)"`) |
| `history` | `messages` (array of `HistoryEntry`) | Full conversation history, in response to a `history` request |
| `status` | `model`, `thinking`, `streaming`, `session_id`, `total_input_tokens`, `total_output_tokens`, `session_cost`, `connected_clients` | Session stats, in response to a `status` request |

> **Note:** There is no `ready` event. The first message you receive after connecting is a `system` notification confirming the connection.

---

## Configuration

All server options live in `~/.synaps-cli/config`:

```
server.token                  = my-secret-token
server.allowed_origins        = http://localhost:3000,https://myapp.com
server.auto_approve_confirms  = true
```

These options can also be supplied as CLI flags at startup:

| Flag | Description |
|------|-------------|
| `--port` | Port to listen on (default: `3145`) |
| `--host` | Host address to bind (default: `127.0.0.1`) |
| `--token` | Auth token (overrides config; empty string disables auth) |
| `--auto-approve-confirms` | Skip confirmation prompts |
| `--allowed-origins` | Comma-separated list of permitted origins |
| `--system` | Override system prompt |
| `--continue` | Continue an existing session |

---

## Use Cases

| Use Case | Description |
|----------|-------------|
| **Web UIs** | Build custom chat interfaces on top of SynapsCLI |
| **Slack / Discord bridges** | Connect messaging platforms to your agent |
| **IDE integrations** | Editor plugins that communicate with the agent in real time |
| **Monitoring dashboards** | Stream live visibility into agent activity |
| **Multi-client** | Multiple frontends sharing a single persistent agent session |
