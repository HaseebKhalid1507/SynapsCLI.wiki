# Tools

SynapsCLI provides 13 built-in tools across two categories: **standard tools** (single call, single response) and **shell tools** (stateful PTY sessions). Tool availability varies by context — see the [availability matrix](#availability-matrix) at the bottom of this page.

---

## Standard Tools

### `bash`

Execute shell commands via `bash -c`.

| Parameter | Type | Required | Default | Notes |
|-----------|------|:--------:|---------|-------|
| `command` | string | ✓ | — | Shell command to execute |
| `timeout` | integer | | `30` | Seconds (default: 30 seconds; no maximum) |

**Behavior:**
- stdout and stderr are combined into a single stream
- ANSI escape codes are stripped from output
- Output is truncated at **30 KB**; streaming output to the TUI is capped at **16,384 bytes**
- Process is killed (SIGKILL) when `timeout` is exceeded; a non-zero exit code returns an error (not just output)
- `sudo` password prompts are intercepted — the user is prompted securely in the TUI and the password is never shown to the model; passwords appearing in output are replaced with `[redacted]`

---

### `read`

Read file contents with line numbers.

| Parameter | Type | Required | Default | Notes |
|-----------|------|:--------:|---------|-------|
| `path` | string | ✓ | — | `~` expansion supported |
| `offset` | integer | | `0` | 0-indexed starting line |
| `limit` | integer | | `500` | Maximum lines to return |

**Behavior:**
- Output is UTF-8 validated
- Binary files return an error with a suggestion to use `bash` + `xxd`
- When the file is longer than `limit`, output ends with `... (N more lines)` indicating the number of remaining lines

---

### `write`

Create or overwrite a file with the provided content.

| Parameter | Type | Required | Default |
|-----------|------|:--------:|---------|
| `path` | string | ✓ | — |
| `content` | string | ✓ | — |

**Behavior:**
- Uses an atomic write (temp file + rename) to prevent partial writes
- Creates parent directories as needed
- Returns a line count and byte count on success
- If the target file already exists, its permissions are read and re-applied to the new file (preserves executable bits)

---

### `edit`

Surgical single-occurrence string replacement within a file.

| Parameter | Type | Required |
|-----------|------|:--------:|
| `path` | string | ✓ |
| `old_string` | string | ✓ |
| `new_string` | string | ✓ |

**Behavior:**
- `old_string` must match **exactly once** in the file — zero or multiple matches are an error
- Prefer `edit` over `write` for targeted changes; it avoids rewriting unrelated content

---

### `grep`

Recursive regex search across files.

| Parameter | Type | Required | Default | Notes |
|-----------|------|:--------:|---------|-------|
| `pattern` | string | ✓ | — | Regex pattern |
| `path` | string | | `.` | Directory or file to search |
| `include` | string | | — | Glob filter (e.g. `*.ts`) |
| `context` | integer | | — | Lines of context before/after each match |

**Behavior:**
- Automatically excludes `.git`, `node_modules`, and `target`
- 15-second timeout; output capped at **50 KB**

---

### `find`

Glob-based file and directory discovery.

| Parameter | Type | Required | Default | Notes |
|-----------|------|:--------:|---------|-------|
| `pattern` | string | ✓ | — | Glob pattern (e.g. `*.rs`) |
| `path` | string | | `.` | Root directory to search |
| `type` | string | | — | `"f"` for files, `"d"` for directories |

**Behavior:**
- Same exclusions as `grep` (`.git`, `node_modules`, `target`)
- 10-second timeout
- Output is **not** truncated — all matching paths are returned (unlike `grep`, which caps output at 50 KB)

---

### `ls`

List directory contents in `ls -lah` format.

| Parameter | Type | Required | Default |
|-----------|------|:--------:|---------|
| `path` | string | | `.` |

---

### `subagent`

Dispatch a specialist AI agent. Blocks until the subagent completes.

| Parameter | Type | Required | Default | Notes |
|-----------|------|:--------:|---------|-------|
| `task` | string | ✓ | — | Instruction passed to the subagent |
| `agent` | string | * | — | Loads `~/.synaps-cli/agents/{name}.md` as system prompt |
| `system_prompt` | string | * | — | Inline system prompt (alternative to `agent`) |
| `model` | string | | `claude-sonnet-4-6` | |
| `timeout` | integer | | `300` | Seconds |

**Behavior:**
- Either `agent` **or** `system_prompt` is required — not both
- The subagent inherits the parent's tool set **minus** `subagent`, `connect_mcp_server`, and `load_skill`
- **Not available to subagents** — recursion is not supported
- On timeout, the subagent returns its **partial results** (not an error) — whatever output was collected up to that point
- Subagent runs are logged to `~/.synaps-cli/logs/subagents/`

---

### `connect_mcp_server`

Connect to an [MCP (Model Context Protocol)](https://modelcontextprotocol.io) server and register its tools.

| Parameter | Type | Required |
|-----------|------|:--------:|
| `server` | string | ✓ |

**Behavior:**
- Server processes are lazy-spawned — the startup cost is paid on first connect
- Tools exposed by the server are registered dynamically and become immediately available
- **Not available to subagents**

---

### `load_skill`

Load a behavioral skill or guideline into the active context.

| Parameter | Type | Required |
|-----------|------|:--------:|
| `skill` | string | ✓ |

**Behavior:**
- Reads a Markdown guideline file and injects it into context
- **Not available to subagents**

---

## Shell Tools

Stateful interactive PTY sessions. Use these when a task requires persistent state across multiple interactions, such as a running server, an SSH session, or a REPL.

| Tool | Description |
|------|-------------|
| `shell_start` | Start a new PTY session. Returns a `session_id` and initial output. |
| `shell_send` | Send input to an active session. Use `\n` for Enter, `\x03` for Ctrl-C, `\x04` for Ctrl-D. |
| `shell_end` | Close the session and release resources. Returns any final output. |

**When to use shell tools instead of `bash`:**

| Scenario | Tool |
|----------|------|
| One-off command, result fits in 30 KB | `bash` |
| Long-running process (dev server, build watcher) | `shell_start` / `shell_send` |
| Interactive program (REPL, TUI, debugger) | `shell_start` / `shell_send` |
| SSH session | `shell_start` / `shell_send` |
| Reading paginated output over time | `shell_start` / `shell_send` |

---

## Availability Matrix

| Tool | TUI | `chat` | `agent` | `subagent` |
|------|:---:|:------:|:-------:|:----------:|
| `bash` | ✓ | ✓ | ✓ | ✓ |
| `read`, `write`, `edit`, `grep`, `find`, `ls` | ✓ | ✓ | ✓ | ✓ |
| `shell_start`, `shell_send`, `shell_end` | ✓ | ✓ | ✓ | ✓ |
| `subagent` | ✓ | ✓ | ✓ | ✗ |
| `connect_mcp_server` | ✓ | ✓ | ✓ | ✗ |
| `load_skill` | ✓ | ✓ | ✓ | ✗ |
| `watcher_exit` | ✗ | ✗ | ✓ | ✗ |
