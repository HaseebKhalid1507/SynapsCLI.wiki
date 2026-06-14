# Event Bus

The event bus allows external systems to push events into a running SynapsCLI session.

---

## Overview

SynapsCLI exposes an inbox that external processes can write to. When a running session detects a new event in the inbox, it processes it inline — enabling monitoring systems, cron jobs, webhooks, and other services to trigger agent behavior without direct user input.

---

## Sending Events

Use `synaps send` to push an event into the running session:

```bash
synaps send "The deploy failed — check the logs"
```

This is equivalent to a user typing the message, but triggered programmatically.

---

## Use Cases

| Scenario | How |
|----------|-----|
| **Monitoring alert** | Alertmanager webhook → script → `synaps send` |
| **Scheduled check** | Cron job → `synaps send "run daily health check"` |
| **CI/CD trigger** | GitHub Action → `synaps send` on failure |
| **Inter-agent communication** | One agent's output → another agent's inbox |
| **IDE integration** | Editor plugin → `synaps send` with file context |

---

## Architecture

```
External System
      │
      ▼
  synaps send ──────► Session Inbox ──────► Running Session
                      (Unix socket)          (processes inline)
```

The event bus implementation lives in `crates/agent-engine/src/events/` (`synaps-engine` crate). Core types (`Event`, `EventSource`, `EventContent`, `Severity`) are defined in `events/types.rs`; the priority queue in `events/queue.rs` places `Critical` events at the front and `High` events after existing criticals.

---

## Event Format

`synaps send` takes plain text as the message, with optional flags to add metadata:

```bash
synaps send "Your message here"
synaps send "ALERT: disk full" --source monitoring --severity high
synaps send "Deploy complete" --channel ops --broadcast
synaps send "Check this file" --content-type text --session my-session
```

The event bus is intentionally simple — it injects messages as if a user typed them. The running agent then decides how to respond.

---

## Integration Patterns

### With Webhooks

```bash
#!/bin/bash
# webhook-handler.sh — called by your monitoring system
synaps send "ALERT: $1" --source uptime-kuma --severity high
```

### With Cron

```cron
0 9 * * * synaps send "Good morning. Check email and summarize."
```

### With systemd Timers

```ini
[Service]
Type=oneshot
ExecStart=/usr/bin/synaps send "run scheduled maintenance check"
```

---

## Relationship to Other Modes

| Mode | Event Bus Role |
|------|---------------|
| TUI | Receives events alongside user input |
| Chat | Receives events on stdin |
| Agent (Watcher) | Primary trigger mechanism for `watch` mode |
| Server | WebSocket messages serve the same purpose |

---

## See Also

- [[Modes and Subcommands]] — `synaps send` command details
- [[Watcher (Supervisor)]] — file-watch triggers use the same event mechanism
- [[WebSocket Server]] — real-time equivalent over WebSocket
