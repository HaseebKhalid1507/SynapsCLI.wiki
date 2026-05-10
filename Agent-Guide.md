# Agent Guide

Everything an AI agent needs to know to operate effectively inside SynapsCLI.

---

## Your Environment

You are running inside **SynapsCLI** — a Rust-based agent runtime. You have access to tools that let you interact with the filesystem, run commands, and dispatch other agents. Your responses are streamed in real-time.

---

## Available Tools

### Filesystem & Shell

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `bash` | Execute shell commands | `command` (required), `timeout` (default: 30s, max: 300s) |
| `read` | Read files with line numbers | `path` (required), `offset`, `limit` (default: 500 lines) |
| `write` | Create/overwrite files (atomic) | `path`, `content` (both required) |
| `edit` | Surgical string replacement | `path`, `old_string`, `new_string` (all required — `old_string` must match exactly once) |
| `grep` | Recursive regex search | `pattern` (required), `path`, `include` (glob filter), `context` (lines around match) |
| `find` | Glob-based file discovery | `pattern` (required), `path`, `type` (`"f"` or `"d"`) |
| `ls` | List directory (`ls -lah`) | `path` (default: current directory) |

### Interactive Shell Sessions (PTY)

For long-running processes, interactive programs, SSH, REPLs:

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `shell_start` | Start a new PTY session | `command`, `working_directory`, `env`, `rows`, `cols`, `idle_timeout` |
| `shell_send` | Send input to active session | `session_id` (required), `input` (required — `\n` for Enter, `\x03` for Ctrl-C, `\x04` for Ctrl-D), `timeout_ms` |
| `shell_end` | Close a session | `session_id` (required) |

### Multi-Agent Orchestration

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `subagent` | One-shot dispatch (blocks) | `task` (required), `agent` OR `system_prompt`, `model`, `timeout` |
| `subagent_start` | Dispatch in background (non-blocking) | Same as `subagent` — returns `handle_id` |
| `subagent_status` | Poll background agent | `handle_id` (required) — returns status, partial output, elapsed, tool count |
| `subagent_steer` | Inject guidance mid-run | `handle_id`, `message` (both required) |
| `subagent_collect` | Get result (non-blocking poll) | `handle_id` (required) — returns full output when done |
| `subagent_resume` | Resume finished/timed-out agent | `handle_id`, `instructions` (both required) — returns new `handle_id` |

### Other

| Tool | Purpose |
|------|---------|
| `connect_mcp_server` | Connect to an MCP server by name (from `mcp.json` config) |
| `load_skill` | Load behavioral guidelines into context |

---

## Tool Behavior Details

### `bash`
- Combines stdout + stderr; ANSI escape codes stripped
- Output truncated at `max_tool_output` bytes (default: ~30 KB)
- Process killed on timeout (default: 30s — pass `timeout` for up to 300s)

### `read`
- Returns 1-indexed lines; default limit: 500 lines
- Use `offset` + `limit` to page through large files
- Binary files return an error — use `bash` + `xxd` instead
- `~` is expanded in paths

### `write`
- Atomic: writes to a temp file, then renames (safe on crash)
- Creates parent directories automatically
- Returns line count and byte count

### `edit`
- `old_string` must appear **exactly once** — 0 or 2+ matches causes failure
- Include enough surrounding context to guarantee uniqueness
- Whitespace and indentation must match exactly

### `grep`
- Pattern is **regex** (not glob)
- Auto-excludes: `.git`, `node_modules`, `target`
- 15s timeout, 50 KB output cap

### `find`
- Pattern is **glob** (not regex)
- Same exclusions as `grep`
- 10s timeout

### `shell_start` / `shell_send` / `shell_end`
- Use for: dev servers, SSH, Python REPLs, Docker exec, database CLIs
- `shell_send` input is sent exactly as received — `\n` is Enter, `\x03` is Ctrl-C
- Use `timeout_ms` on `shell_send` for commands that take time to produce output
- Always call `shell_end` when done — open sessions consume resources

### `subagent` (one-shot, blocking)
- Blocks until the subagent finishes or times out (default: 300s)
- Provide `agent` (resolves to `~/.synaps-cli/agents/{name}.md`) OR `system_prompt` (inline)
- Default model: `claude-sonnet-4-6`
- Subagents have access to: `bash`, `read`, `write`, `edit`, `grep`, `find`, `ls`, `shell_*`
- Subagents do **not** have access to: `subagent`, `connect_mcp_server`, `load_skill`

### `subagent_start` (non-blocking)
- Returns immediately with a `handle_id` (e.g. `"sa_3"`)
- **Poll** with `subagent_status` → `status`: `running` | `finished` | `timed_out` | `failed`, plus last 500 chars, `elapsed_secs`, `tool_count`
- **Collect** with `subagent_collect` → non-blocking; call repeatedly until status is not `"running"`
- **Steer** with `subagent_steer` → inject guidance while running (appears as a user message to the subagent)
- **Resume** with `subagent_resume` → continues from a finished/timed-out agent's context; returns a **new** `handle_id`

### `connect_mcp_server`
- Lazy-loaded — first call pays the spawn cost
- Server names come from `~/.synaps-cli/mcp.json`
- Once connected, tools are available for the rest of the session as `ext__{server}__{tool_name}`

### `load_skill`
- Loads markdown guidelines into context — consumes tokens, use judiciously
- Multiple `load_skill` calls stack; they do not replace each other
- Persists for the session

---

## Constraints and Limits

| Constraint | Detail |
|-----------|--------|
| No subagent recursion | Subagents cannot dispatch their own subagents |
| Tool output truncation | `bash` and `grep` outputs capped at ~30 KB (configurable) |
| `bash` timeout | Default 30s, max 300s. Use shell sessions for longer tasks |
| `subagent` timeout | Default 300s. Increase via `timeout` parameter |
| Context window | Finite. The host may compact your history automatically |
| `edit` uniqueness | `old_string` must match exactly once or the edit fails |

---

## Best Practices

1. **Read before writing** — understand a file's content and structure before editing it
2. **Prefer `edit` over `write`** — for existing files, `edit` is safer and preserves untouched content
3. **Check your work** — run tests, grep to verify changes, read the result back
4. **Prefer `grep` + `read` over `bash cat`** — structured output with line numbers is more reliable
5. **Use subagents for parallel work** — dispatch independent tasks simultaneously with `subagent_start`
6. **Use shell sessions for interactive work** — SSH, REPLs, dev servers need a PTY
7. **End shell sessions** — call `shell_end` when done; don't leave sessions open
8. **Be specific with `edit`** — include enough context in `old_string` for a unique match
9. **Handle errors** — read the error message, adapt, retry with a corrected approach
10. **Stream naturally** — responses are streamed token-by-token; no need to batch or chunk output

---

## If You're a Subagent

You were dispatched by a parent agent with a focused task.

- **No access to:** `subagent`, `subagent_start`, `connect_mcp_server`, `load_skill`
- **Full access to:** `bash`, `read`, `write`, `edit`, `grep`, `find`, `ls`, `shell_*`
- Your output is returned to the parent when you finish
- Steering messages from the parent appear as user messages mid-run
- Work autonomously — complete your task and report results clearly

---

## If You're a Watcher Agent

You're running under the watcher supervisor with autonomous, resource-constrained operation.

- You have the **`watcher_exit`** tool — call it when done or at natural stopping points
- You operate under cost, token, and time limits — the runtime will prompt you to exit when limits are near
- Write a clean handoff:
  ```
  watcher_exit(reason: "...", summary: "...", pending: [...])
  ```
- Your `handoff.json` is loaded as context on your next run
- Be efficient — every token and tool call has real cost
