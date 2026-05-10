# WebSocket Server

SynapsCLI's WebSocket server mode exposes the agent as a persistent API, enabling external tools and UIs to connect over a long-lived, bidirectional channel.

## Starting the Server

```bash
synaps server
```

The server binds to a configured port and emits a `ready` event to each client on successful connection.

---

## Security

Four independent layers of protection are applied to every connection.

### Token Authentication

An auth token is auto-generated at boot if one is not configured. All clients must supply it via one of two methods:

| Method | Example |
|--------|---------|
| Query parameter | `ws://host:port?token=YOUR_TOKEN` |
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
server.auto_approve = true
```

> **Warning:** Only enable this for integrations where you control all message input.

---

## Connecting

```javascript
const ws = new WebSocket('ws://localhost:PORT?token=YOUR_TOKEN');

ws.onopen = () => {
  // Server immediately sends a `ready` event with session info
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  // Dispatch on data.type to handle streaming events
};
```

---

## Protocol

The WebSocket protocol is structurally identical to the [RPC Protocol](RPC-Protocol) — the same JSON message shapes are used. The transport differs: frames are sent over WebSocket rather than stdio.

### Events — Server → Client

| Type | Description |
|------|-------------|
| `ready` | Connection established; includes session ID and model |
| `message_update` | Streaming text delta |
| `subagent_start` | Subagent spawned |
| `subagent_update` | Subagent progress update |
| `subagent_done` | Subagent finished; includes result preview and duration |
| `agent_end` | Turn complete; includes usage stats |
| `error` | Protocol or runtime error |

### Commands — Client → Server

| Type | Description |
|------|-------------|
| `prompt` | Send a user message |
| `compact` | Compress conversation history |
| `new_session` | Start a fresh session |
| `abort` | Cancel an in-flight stream |
| `set_model` | Switch the active model |
| `get_messages` | Retrieve full message history |
| `get_session_stats` | Retrieve token and cost info |

See [RPC Protocol](RPC-Protocol) for full field-level documentation of each message type.

---

## Configuration

All server options live in `~/.synaps-cli/config`:

```
server.token           = my-secret-token
server.allowed_origins = http://localhost:3000,https://myapp.com
server.auto_approve    = true
```

---

## Use Cases

| Use Case | Description |
|----------|-------------|
| **Web UIs** | Build custom chat interfaces on top of SynapsCLI |
| **Slack / Discord bridges** | Connect messaging platforms to your agent |
| **IDE integrations** | Editor plugins that communicate with the agent in real time |
| **Monitoring dashboards** | Stream live visibility into agent activity |
| **Multi-client** | Multiple frontends sharing a single persistent agent session |
