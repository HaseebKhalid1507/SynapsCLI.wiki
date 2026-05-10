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
trigger = "manual"
model = "claude-sonnet-4-6"
thinking = "high"

[trigger]
paths = ["./src"]
patterns = ["*.rs", "*.toml"]
debounce_secs = 3

[limits]
max_session_tokens = 100000
max_session_duration_mins = 60
max_session_cost_usd = 0.50
max_daily_cost_usd = 10.0
max_tool_calls = 200
cooldown_secs = 10
max_retries = 3

[boot]
message = "Boot at {timestamp}. Handoff: {handoff}. Trigger: {trigger_context}"

[heartbeat]
interval_secs = 30
stale_threshold_secs = 120

[hooks]
notify_inbox = false
```

### `[agent]`

| Field | Description |
|-------|-------------|
| `trigger` | When to run the agent: `manual`, `always`, or `watch` |
| `model` | Model identifier passed to the agent session |
| `thinking` | Thinking budget: `low`, `medium`, or `high` |

### `[trigger]`

Used only when `trigger = "watch"`. Controls the file-system watcher.

| Field | Default | Description |
|-------|---------|-------------|
| `paths` | — | List of directory paths to monitor |
| `patterns` | — | Glob patterns to match (e.g. `"*.rs"`) |
| `debounce_secs` | `3` | Quiet period after last change before the agent fires |

### `[limits]`

| Field | Default | Description |
|-------|---------|-------------|
| `max_session_tokens` | — | Hard token cap per session |
| `max_session_duration_mins` | `60` | Wall-clock minutes before graceful exit |
| `max_session_cost_usd` | `0.50` | USD cost ceiling per session |
| `max_daily_cost_usd` | — | USD cost ceiling across all sessions in a calendar day |
| `max_tool_calls` | — | Maximum number of tool calls allowed in one session |
| `cooldown_secs` | `10` | Minimum wait between session end and next restart |
| `max_retries` | `3` | How many times to retry after a crash before giving up |

### `[boot]`

Controls the initial message injected at the start of each agent session.

| Field | Description |
|-------|-------------|
| `message` | Template string. Supports `{timestamp}`, `{handoff}`, `{trigger_context}` |

### `[heartbeat]`

| Field | Default | Description |
|-------|---------|-------------|
| `interval_secs` | `30` | How often the agent updates the `heartbeat` file |
| `stale_threshold_secs` | `120` | Seconds of silence before the watcher considers the agent stale |

### `[hooks]`

| Field | Default | Description |
|-------|---------|-------------|
| `notify_inbox` | `false` | Send a notification to your inbox when an agent session ends |

---

## Trigger Modes

| Mode | Behavior |
|------|----------|
| `manual` | Runs only when explicitly started via `synaps watcher deploy` |
| `always` | Auto-restarts with `cooldown_secs` delay after each session ends |
| `watch` | Triggered by file-system changes in `[trigger].paths` (via the `notify` crate) |

---

## Commands

```bash
synaps watcher                    # Start the supervisor daemon (background)
synaps watcher run                # Start the supervisor daemon in the foreground
synaps watcher init <name>        # Initialize a new agent directory with default config
synaps watcher list               # List all registered agents and their current state
synaps watcher status             # Show all agents and their current state
synaps watcher deploy <agent>     # Start or restart a specific agent
synaps watcher stop <agent>       # Stop a running agent
synaps watcher logs <agent>       # Stream or view agent logs
synaps watcher once <agent>       # Run agent once and exit (ignores trigger mode)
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

## Runtime Behaviors

### Crash Restart & Exponential Backoff

When an agent crashes unexpectedly the watcher restarts it, but applies exponential backoff to avoid rapid crash-loops:

```
restart_delay = min(cooldown_secs × 2^(consecutive_crashes − 1), 300)
```

Examples with `cooldown_secs = 10`:

| Crash # | Delay |
|---------|-------|
| 1 | 10 s |
| 2 | 20 s |
| 3 | 40 s |
| 4 | 80 s |
| 5+ | 300 s (cap) |

The counter resets after a session that exits cleanly.

### Exit Code Semantics

| Exit code | Meaning | Watcher action |
|-----------|---------|----------------|
| `0` | Clean exit | Restart per trigger mode |
| `1` | Generic error / crash | Restart with exponential backoff |
| `2` | **Daily cost limit reached** | Agent is **stopped** until midnight or manual `deploy` |

### IPC Socket & PID File

The watcher daemon exposes a Unix domain socket for all subcommand communication:

```
~/.synaps-cli/watcher/watcher.sock   # IPC socket
~/.synaps-cli/watcher/watcher.pid    # PID file
```

Both files are removed automatically when the daemon shuts down cleanly.

### Agent Name Rules

Agent names must match `[a-zA-Z0-9_-]` — letters, digits, hyphens, and **underscores** are allowed. (This differs from session names, which do not permit underscores.)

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
