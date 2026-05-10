# Modes and Subcommands

`synaps` is a single binary with multiple modes of operation. The default (no subcommand) launches the interactive TUI.

---

## Quick Reference

| Mode | Invocation | Interface | Use Case |
|------|-----------|-----------|----------|
| [TUI](#tui-mode-default) | `synaps` | Interactive terminal UI | Day-to-day use |
| [Chat](#chat-mode-headless) | `synaps chat` | stdout stream | Scripting, piping |
| [Agent](#agent-mode) | `synaps agent` | Headless | Background tasks |
| [Watcher](#watcher-mode-supervisor) | `synaps watcher` | Daemon + subcommands | Agent supervision |
| [Server](#server-mode) | `synaps server` | WebSocket API | Remote integrations |
| [RPC](#rpc-mode) | `synaps rpc` | JSON-RPC stdio | Bridge integrations |
| [Send](#send-mode) | `synaps send` | One-shot stdin | External event injection |

---

## TUI Mode (Default)

Launches the full interactive terminal UI powered by Ratatui. Sessions are auto-saved as JSONL.

```bash
synaps                              # Launch interactive TUI
synaps --continue                   # Resume last session
synaps --continue my-project        # Resume named session or chain
synaps --system "You are a poet"    # Custom system prompt (inline)
synaps --system ./prompt.md         # Custom system prompt (from file)
synaps --no-extensions              # Disable all extensions
synaps --profile work               # Use a named profile
```

**Features:**
- Markdown rendering and syntax highlighting
- Streaming responses
- Slash commands, settings modal, model picker
- Extension hooks, MCP, skills, sessions, compaction, event bus
- Session persistence (auto-saved as JSONL)

---

## Chat Mode (Headless)

Full engine — MCP, extensions, skills, sessions, compaction, event bus — without the TUI. Streams output to stdout.

```bash
synaps chat
echo "explain recursion" | synaps chat
```

Ideal for scripting, piping into other tools, or any context where a terminal UI is unwanted.

---

## Agent Mode

Headless autonomous worker intended to be launched and supervised by the [Watcher](#watcher-mode-supervisor).

```bash
synaps agent
```

- Reads config from the watcher agent directory
- Has access to the `watcher_exit` tool for graceful self-shutdown
- Designed for long-running background tasks

> Run `synaps agent` directly only for debugging. In production, use `synaps watcher deploy`.

---

## Watcher Mode (Supervisor)

Supervisor daemon for managing headless agents. Communicates with agents over a Unix socket.

```bash
synaps watcher run                           # Start the watcher daemon (foreground)
synaps watcher init my-agent                 # Initialize a new agent directory
synaps watcher list                          # List all configured agents
synaps watcher once my-agent                 # Run an agent once and exit
synaps watcher status                        # Show all agent states
synaps watcher status my-agent               # Detailed view for a single agent
synaps watcher logs my-agent                 # View agent logs
synaps watcher logs my-agent --follow        # Follow (tail) agent logs live
synaps watcher logs my-agent --session 3     # Logs for a specific session number
synaps watcher logs my-agent --last 50       # Show last N log lines
```

**Subcommands:**

| Subcommand | Description |
|------------|-------------|
| `run` | Start the watcher daemon in the foreground |
| `init <name>` | Initialize a new agent directory scaffold |
| `list` | List all configured agents and their current state |
| `once <name>` | Run a named agent once and exit (no restart) |
| `status [name]` | Show all agent states; pass a name for a detailed single-agent view |
| `logs <name>` | View agent logs (`--follow`/`-f`, `--session <N>`, `--last <N>`) |

**Per-agent limits:**

| Limit | Description |
|-------|-------------|
| Tokens | Maximum token spend |
| Cost | Maximum dollar cost |
| Duration | Maximum wall-clock runtime |
| Retries | Restart attempts on failure |

**Trigger modes:**

| Mode | Behavior |
|------|----------|
| `manual` | Start only on explicit deploy |
| `always` | Restart automatically after exit |
| `watch` | Trigger on file system changes |

---

## Server Mode

Exposes a WebSocket API for remote clients.

```bash
synaps server
```

- Token authentication (auto-generated or configured)
- Origin validation
- Message size caps
- Full response streaming over WebSocket

---

## RPC Mode

Line-delimited JSON-RPC over stdin/stdout. One process equals one session.

```bash
synaps rpc
```

- Protocol version 1
- Designed for bridge integrations (Slack, Discord, etc.)
- Each spawned process maintains its own isolated session

---

## Send Mode

Pushes a plain-text message into a running session's inbox. Used by external systems to trigger agent behavior without holding a persistent connection.

```bash
synaps send "the website is down" --source uptime-kuma --severity high
synaps send "run daily health check"
synaps send "deploy failed" --broadcast
```

---

## Other Commands

```bash
synaps login          # OAuth PKCE flow for Claude Pro/Max accounts
synaps status         # Account usage stats and reset times
synaps --version      # Print the binary version
synaps --help         # Print help text
```

---

## Session Resolution (`--continue`)

When `--continue <name>` is passed, the argument is resolved in this order:

| Priority | Source | Location |
|----------|--------|----------|
| 1 | Chain bookmark name | `~/.synaps-cli/chains/` |
| 2 | Session alias | Set via `/saveas` |
| 3 | Partial session ID | Prefix match |

Name your sessions and chains to make resumption predictable:

```bash
# Save a session alias inside TUI
/saveas my-project

# Resume it later
synaps --continue my-project
```
