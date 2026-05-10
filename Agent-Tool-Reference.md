# Agent Tool Reference

Complete parameter reference for all tools available to agents inside SynapsCLI. This is the authoritative specification — when in doubt, this page is correct.

---

## Table of Contents

- [bash](#bash)
- [read](#read)
- [write](#write)
- [edit](#edit)
- [grep](#grep)
- [find](#find)
- [ls](#ls)
- [shell\_start](#shell_start)
- [shell\_send](#shell_send)
- [shell\_end](#shell_end)
- [subagent](#subagent)
- [subagent\_start](#subagent_start)
- [subagent\_status](#subagent_status)
- [subagent\_steer](#subagent_steer)
- [subagent\_collect](#subagent_collect)
- [subagent\_resume](#subagent_resume)
- [connect\_mcp\_server](#connect_mcp_server)
- [load\_skill](#load_skill)
- [watcher\_exit](#watcher_exit-watcher-agents-only)

---

## bash

Execute a shell command via `bash -c`.

```json
{
  "command": "ls -la /tmp",
  "timeout": 30
}
```

| Parameter | Type | Required | Default | Constraints |
|-----------|------|----------|---------|-------------|
| `command` | string | ✓ | — | Any valid bash command |
| `timeout` | integer | | 30 | Default: 30 seconds; no maximum |

**Behavior:**
- Runs `bash -c "<command>"` in the working directory
- stdout and stderr are combined
- ANSI escape codes stripped from output
- Output truncated at `max_tool_output` (default ~30 KB) — truncated output ends with `[output truncated at N]`
- Streaming output to the TUI is capped at **16,384 bytes**
- Process killed (SIGKILL) on timeout — non-zero exit codes return an **error** (not just output)
- `sudo` password prompts are intercepted — the user is prompted securely in the TUI and the password is never shown to the model; passwords appearing in output are replaced with `[redacted]`
- Process is always cleaned up on drop

**Common patterns:**
```json
{ "command": "cargo test 2>&1", "timeout": 120 }
{ "command": "find . -name '*.rs' | head -20" }
{ "command": "git diff --stat" }
{ "command": "cat large-file.txt | head -100" }
```

---

## read

Read a file's contents with line numbers.

```json
{
  "path": "src/main.rs",
  "offset": 0,
  "limit": 500
}
```

| Parameter | Type | Required | Default | Constraints |
|-----------|------|----------|---------|-------------|
| `path` | string | ✓ | — | `~` expanded |
| `offset` | integer | | `0` | 0-indexed line number |
| `limit` | integer | | `500` | Max lines to return |

**Behavior:**
- Returns lines prefixed with 1-indexed line numbers
- UTF-8 validated — binary files return an error; use `bash` + `xxd` instead
- `~` resolves to the home directory
- Paginate large files with `offset` + `limit`
- When the file is longer than `limit`, output ends with `... (N more lines)` indicating the number of remaining lines

**Output format:**
```
1  use std::io;
2
3  fn main() {
4      println!("hello");
5  }
```

---

## write

Create or completely overwrite a file.

```json
{
  "path": "src/new_file.rs",
  "content": "fn hello() {\n    println!(\"world\");\n}\n"
}
```

| Parameter | Type | Required |
|-----------|------|----------|
| `path` | string | ✓ |
| `content` | string | ✓ |

**Behavior:**
- **Atomic write** — writes to a temp file in the same directory, then renames. No partial writes on crash.
- Creates parent directories if they don't exist
- Returns: `"Wrote N lines (M bytes) to <path>"`
- Overwrites existing files completely — use [`edit`](#edit) for surgical changes
- If the target file already exists, its permissions are read and re-applied to the new file (preserves executable bits)

---

## edit

Replace a unique string occurrence in a file.

```json
{
  "path": "src/main.rs",
  "old_string": "fn main() {\n    println!(\"hello\");\n}",
  "new_string": "fn main() {\n    println!(\"hello world\");\n}"
}
```

| Parameter | Type | Required |
|-----------|------|----------|
| `path` | string | ✓ |
| `old_string` | string | ✓ |
| `new_string` | string | ✓ |

**Behavior:**
- `old_string` must appear **exactly once** in the file
- 0 matches → `error: old_string not found in file`
- 2+ matches → `error: old_string appears N times — must be unique`
- Whitespace, indentation, and newlines must match exactly

**Tips:**
- Always [`read`](#read) the file first to get exact content
- Include 2–3 lines of surrounding context to ensure uniqueness
- Spaces and tabs are not interchangeable — match exactly what's in the file
- For multi-line edits, include all intermediate newlines in `old_string`

---

## grep

Search file contents using regex patterns.

```json
{
  "pattern": "fn\\s+main",
  "path": "src/",
  "include": "*.rs",
  "context": 2
}
```

| Parameter | Type | Required | Default |
|-----------|------|----------|---------|
| `pattern` | string | ✓ | — (regex) |
| `path` | string | | `.` |
| `include` | string | | — (glob filter, e.g. `*.rs`) |
| `context` | integer | | `0` (lines before/after each match) |

**Behavior:**
- Recursive search from `path`
- Auto-excludes: `.git/`, `node_modules/`, `target/`
- 15-second timeout
- Output capped at 50 KB
- `pattern` is a **regex**, not a glob — escape special characters (e.g. `\\.` for a literal dot)

**Output format:**
```
src/main.rs:3:fn main() {
src/lib.rs:15:fn main_inner() {
```

---

## find

Find files by name using glob patterns.

```json
{
  "pattern": "*.rs",
  "path": "src/",
  "type": "f"
}
```

| Parameter | Type | Required | Default |
|-----------|------|----------|---------|
| `pattern` | string | ✓ | — (glob) |
| `path` | string | | `.` |
| `type` | string | | — |

**`type` values:**

| Value | Meaning |
|-------|---------|
| `"f"` | Files only |
| `"d"` | Directories only |
| *(omit)* | Both |

**Behavior:**
- Recursive from `path`
- Auto-excludes: `.git/`, `node_modules/`, `target/`
- 10-second timeout
- Output is **not** truncated — all matching paths are returned (unlike `grep`, which caps output at 50 KB)
- `pattern` is a **glob**, not a regex — use `*`, `?`, `[abc]`

---

## ls

List directory contents.

```json
{
  "path": "/home/user/project"
}
```

| Parameter | Type | Required | Default |
|-----------|------|----------|---------|
| `path` | string | | `.` |

**Behavior:** Returns `ls -lah` formatted output — permissions, size, modification date, and name.

---

## shell_start

Start a new interactive PTY shell session.

```json
{
  "command": "python3",
  "working_directory": "/tmp/project",
  "env": { "PYTHONPATH": "/opt/lib" },
  "rows": 24,
  "cols": 80,
  "idle_timeout": 300
}
```

| Parameter | Type | Required | Default |
|-----------|------|----------|---------|
| `command` | string | | User's default shell |
| `working_directory` | string | | Current directory |
| `env` | object | | `{}` |
| `rows` | integer | | `24` |
| `cols` | integer | | `80` |
| `readiness_timeout_ms` | integer | | (system default) |
| `idle_timeout` | integer | | (system default) |

**Returns:** `[Session <id> | <status>]\n<initial_output>`

**Use for:** SSH sessions, REPLs, dev servers, Docker exec, database CLIs, or any process requiring interactive input.

> For one-shot commands, prefer [`bash`](#bash) — it's simpler and auto-cleans up.

---

## shell_send

Send input to an active shell session.

```json
{
  "session_id": "sess_1",
  "input": "ls -la\n",
  "timeout_ms": 5000
}
```

| Parameter | Type | Required | Default |
|-----------|------|----------|---------|
| `session_id` | string | ✓ | — |
| `input` | string | ✓ | — |
| `timeout_ms` | integer | | (system default) |

**Input is sent exactly as received after JSON parsing:**

| JSON escape | Sends |
|-------------|-------|
| `\n` | Enter (newline) |
| `\x03` | Ctrl-C |
| `\x04` | Ctrl-D (EOF) |
| `\t` | Tab |

**Returns:** Output produced after sending the input. If the session exits, the exit status is appended.

---

## shell_end

Close an interactive shell session and free its resources.

```json
{
  "session_id": "sess_1"
}
```

| Parameter | Type | Required |
|-----------|------|----------|
| `session_id` | string | ✓ |

**Always call this when done.** Open sessions hold a PTY and process — they are not garbage collected automatically.

---

## subagent

Dispatch a one-shot subagent. **Blocks until complete.**

```json
{
  "task": "Review src/auth.rs for security issues",
  "agent": "security",
  "model": "claude-sonnet-4-6",
  "timeout": 600
}
```

| Parameter | Type | Required | Default |
|-----------|------|----------|---------|
| `task` | string | ✓ | — |
| `agent` | string | *† | — |
| `system_prompt` | string | *† | — |
| `model` | string | | `claude-sonnet-4-6` |
| `timeout` | integer | | `300` |

*† Exactly one of `agent` or `system_prompt` is required.

**Behavior:** Blocks until the subagent finishes or the timeout is reached. On timeout, returns **partial results** (not an error) — whatever output was collected up to that point. Subagent runs are logged to `~/.synaps-cli/logs/subagents/`.

> For fire-and-forget or parallel tasks, use [`subagent_start`](#subagent_start).

---

## subagent_start

Dispatch a reactive subagent. **Returns immediately.**

Accepts the same parameters as [`subagent`](#subagent).

**Returns:** A `handle_id` string (e.g. `"sa_3"`) for use with the `subagent_*` polling tools.

---

## subagent_status

Poll a reactive subagent's current state.

```json
{ "handle_id": "sa_3" }
```

**Returns:**
```json
{
  "handle_id": "sa_3",
  "agent_name": "spike",
  "status": "running",
  "partial_output": "...last 500 chars...",
  "elapsed_secs": 12.4,
  "tool_count": 7
}
```

**Status values:**

| Status | Meaning |
|--------|---------|
| `running` | Still executing |
| `finished` | Completed successfully |
| `timed_out` | Hit the timeout |
| `failed` | Exited with an error |

---

## subagent_steer

Inject guidance into a **running** subagent.

```json
{
  "handle_id": "sa_3",
  "message": "Focus on the auth module, skip tests"
}
```

| Parameter | Type | Required |
|-----------|------|----------|
| `handle_id` | string | ✓ |
| `message` | string | ✓ |

**Returns:** `{"acknowledged": true}` on success, or an error if the subagent is not in `running` state.

---

## subagent_collect

Get a reactive subagent's result (non-blocking).

```json
{ "handle_id": "sa_3" }
```

| State | Returns |
|-------|---------|
| Still running | Status + partial output (last 500 chars) |
| Finished | Full output + final status |

Poll in a loop until `status` ≠ `"running"`.

---

## subagent_resume

Resume a finished, timed-out, or failed subagent with new instructions.

```json
{
  "handle_id": "sa_3",
  "instructions": "Continue from where you stopped. Also check the config module."
}
```

| Parameter | Type | Required |
|-----------|------|----------|
| `handle_id` | string | ✓ |
| `instructions` | string | ✓ |

**Returns:** A new `handle_id` (e.g. `"sa_4"`). The resumed subagent has the full conversation history from the original run.

**Constraint:** Only valid for subagents in `finished`, `timed_out`, or `failed` state. Calling on a `running` subagent returns an error.

---

## connect_mcp_server

Connect to a configured MCP server and make its tools available.

```json
{ "server": "filesystem" }
```

| Parameter | Type | Required |
|-----------|------|----------|
| `server` | string | ✓ |

**Behavior:**
- Server names are defined in `~/.synaps-cli/mcp.json`
- Once connected, the server's tools are available as `ext__{server}__{tool_name}`
- Example: connecting `filesystem` exposes `ext__filesystem__read_file`, etc.

---

## load_skill

Load a behavioral skill file into the agent's context.

```json
{ "skill": "systematic-debugging" }
```

| Parameter | Type | Required |
|-----------|------|----------|
| `skill` | string | ✓ |

**Behavior:** Reads a Markdown skill file and injects it into context. Skill content consumes tokens — load only what's needed for the current task.

---

## watcher_exit *(watcher agents only)*

Signal task completion and write handoff state. Causes a graceful exit.

```json
{
  "reason": "Completed all assigned tasks",
  "summary": "Fixed 3 bugs in auth module, added tests",
  "pending": ["Performance optimization", "Update docs"],
  "context": { "last_file": "src/auth.rs" }
}
```

| Parameter | Type | Required |
|-----------|------|----------|
| `reason` | string | ✓ |
| `summary` | string | ✓ |
| `pending` | array of strings | |
| `context` | object | |

**Availability:** Only callable by agents running under `synaps watcher`. Calling it outside that context is an error.

**Behavior:** Writes `reason`, `summary`, `pending`, and `context` to the handoff record, then exits gracefully. The next watcher invocation will receive this state.
