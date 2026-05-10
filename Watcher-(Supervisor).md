# Watcher (Supervisor)

The watcher is SynapsCLI's supervisor daemon for autonomous headless agents. It spawns and manages `synaps agent` processes — AI workers that run in the background without a TUI. Each agent has its own config, system prompt, state, limits, and logs.

---

## Architecture

```
synaps watcher (supervisor daemon)
  ├── Agent: deploy-bot (running)
  ├── Agent: monitor (watching files)
  └── Agent: reporter (cooldown)
```

The daemon communicates with the CLI over a Unix socket. All subcommands (`deploy`, `status`, `stop`, `logs`) route through the socket protocol defined in `src/watcher/ipc.rs`.

---

## Agent Directory Structure

Each managed agent lives at `~/.synaps-cli/watcher/{name}/`.

```
~/.synaps-cli/watcher/my-agent/
├── config.toml          # Agent configuration
├── soul.md              # System prompt
├── handoff.json         # State from last session
├── stats.json           # Usage statistics
├── heartbeat            # Last-active timestamp
└── logs/                # Per-session logs
```

---

## Configuration

**`~/.synaps-cli/watcher/{name}/config.toml`**

```toml
[agent]
trigger = "manual"                    # manual | always | watch
model = "claude-sonnet-4-6"
thinking = "high"

[limits]
max_session_tokens = 100000
max_session_duration_mins = 30
max_session_cost_usd = 1.0
max_daily_cost_usd = 10.0
max_tool_calls = 200
cooldown_secs = 60
max_retries = 3

[watch]
paths = ["./src"]                     # Only used when trigger = "watch"
patterns = ["*.rs", "*.toml"]
```

---

## Trigger Modes

| Mode | Behavior |
|------|----------|
| `manual` | Runs only when explicitly started via `synaps watcher deploy` |
| `always` | Auto-restarts with `cooldown_secs` delay after each session ends |
| `watch` | Triggered by file-system changes in `[watch].paths` (via the `notify` crate) |

---

## Commands

```bash
synaps watcher                    # Start the supervisor daemon
synaps watcher status             # Show all agents and their current state
synaps watcher deploy <agent>     # Start or restart a specific agent
synaps watcher stop <agent>       # Stop a running agent
synaps watcher logs <agent>       # Stream or view agent logs
```

---

## Limits and Safety

Every agent session is bounded by the values in `[limits]`. When any limit is reached:

1. The runtime signals the agent to call the `watcher_exit` tool.
2. The agent writes `handoff.json` — what it was doing and what remains.
3. The process exits gracefully.
4. Depending on trigger mode, the agent may restart after `cooldown_secs`.

> **Note:** `watcher_exit` is only available to agents running under the watcher. It is not present in interactive sessions.

---

## Handoff Protocol

Handoffs enable multi-session continuity for long-running tasks.

| Event | Action |
|-------|--------|
| Agent exits (any reason) | Writes current state to `handoff.json` |
| Agent starts next session | Receives `handoff.json` contents as initial context |

This allows work to resume across token-budget resets, restarts, or cooldown periods without losing context.

---

## Use Cases

| Agent | Trigger | Description |
|-------|---------|-------------|
| CI/CD agent | `watch` | Detects commits, runs tests, reports results |
| Monitoring agent | `always` | Periodically checks system health between cooldowns |
| Research agent | `manual` | Long-running analysis with explicit token budgets |
| Code generation | `watch` | Triggered by file changes, generates boilerplate |
| Scheduled tasks | `manual` | Invoked by cron or systemd timers |

---

## Tips

- **Start with `manual` trigger** when setting up a new agent — easier to test before enabling auto-restart.
- **Set conservative limits first.** You can always raise `max_session_cost_usd` or `max_daily_cost_usd` once behavior is validated.
- **`max_daily_cost_usd` is a hard ceiling** across all sessions for that agent — essential for `always` and `watch` triggers.
- **The `heartbeat` file** is updated each time the agent is active; use it for external health checks or monitoring scripts.
- **Logs are per-session** inside `logs/` — useful for auditing what each individual run did.
