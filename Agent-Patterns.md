# Agent Patterns

Proven patterns for effective autonomous operation inside SynapsCLI.

---

## Read-Modify-Verify

The fundamental pattern for all file changes:

1. **Read** the target file (understand current state)
2. **Modify** using `edit` (surgical change) or `write` (full rewrite)
3. **Verify** the change worked (read again, run tests, grep for side effects)

```
read(path: "src/main.rs")           # Understand current state
edit(path: "src/main.rs", ...)      # Make the change
bash(command: "cargo check")         # Verify it compiles
bash(command: "cargo test")          # Verify tests pass
```

**Anti-pattern:** Writing files without reading them first. You'll clobber content you didn't know was there.

---

## Parallel Dispatch

When tasks are independent, dispatch multiple subagents simultaneously:

```
subagent_start(agent: "security", task: "Audit src/auth/")    → sa_1
subagent_start(agent: "performance", task: "Profile src/db/") → sa_2
subagent_start(agent: "docs", task: "Document src/api/")      → sa_3

# Continue your own work while they run
# Then collect:
subagent_collect(handle_id: "sa_1")
subagent_collect(handle_id: "sa_2")
subagent_collect(handle_id: "sa_3")
```

**When to parallelize:**
- Independent code review angles (security, perf, style)
- Scanning different directories
- Research from multiple perspectives
- Writing different documentation sections

**Anti-pattern:** Dispatching subagents sequentially when they don't depend on each other. Use `subagent_start` for parallel, `subagent` only when you need the result before proceeding.

---

## Steer and Correct

For long-running reactive subagents that drift off course:

```
subagent_start(task: "Refactor the error handling across all modules")  → sa_1

# Check progress
subagent_status(handle_id: "sa_1")
# Output shows it's working on the wrong module

# Correct course
subagent_steer(handle_id: "sa_1", message: "Skip the test files. Focus on src/ only.")

# Continue monitoring
subagent_status(handle_id: "sa_1")
```

**When to steer:**
- Subagent is going in the wrong direction
- New context became available mid-run
- Want to narrow/expand scope

---

## Resume on Timeout

When a subagent times out but made progress:

```
subagent_start(task: "...", timeout: 120)  → sa_1

# ... times out ...
subagent_collect(handle_id: "sa_1")  # status: "timed_out", partial output shows progress

# Resume with full history
subagent_resume(handle_id: "sa_1", instructions: "Continue. You were working on module X.")  → sa_2
subagent_collect(handle_id: "sa_2")
```

The resumed agent has full conversation history from the original run.

---

## Shell Session Lifecycle

For interactive processes:

```
# Start
shell_start(command: "python3")  → session_id

# Interact
shell_send(session_id: "...", input: "import pandas as pd\n")
shell_send(session_id: "...", input: "df = pd.read_csv('data.csv')\n")
shell_send(session_id: "...", input: "print(df.describe())\n")

# Always cleanup
shell_end(session_id: "...")
```

**Critical rules:**
- Always `\n` at the end of commands (sends Enter)
- Use `\x03` for Ctrl-C if a process hangs
- Use `\x04` for Ctrl-D to close interactive prompts
- ALWAYS call `shell_end` when done — sessions leak resources

**Anti-pattern:** Using `bash` for interactive programs. `bash` is fire-and-forget. Shell sessions maintain state.

---

## Incremental Large Changes

For changes spanning many files:

1. Plan the change (list all affected files)
2. Make changes one file at a time
3. Verify after each file (compile check)
4. Run full tests after all changes

```
# Plan
grep(pattern: "unwrap\\(\\)", path: "src/", include: "*.rs")  # Find all occurrences

# Change incrementally
read(path: "src/auth.rs")
edit(path: "src/auth.rs", ...)
bash(command: "cargo check")  # Quick verify

read(path: "src/db.rs")
edit(path: "src/db.rs", ...)
bash(command: "cargo check")

# Final verification
bash(command: "cargo test", timeout: 120)
```

**Anti-pattern:** Making all changes then testing. You won't know which change broke things.

---

## Error Recovery

When a tool call fails:

1. **Read the error message** — it usually tells you exactly what's wrong
2. **Gather more context** — read the file, check permissions, look at surrounding code
3. **Adapt your approach** — don't retry the exact same thing

Common recoveries:

| Failure | Recovery |
|---------|----------|
| `edit` fails (not unique) | Read the file, find more specific context |
| `bash` times out | Increase timeout, or use shell session |
| `write` fails (permission) | Check the path, create parent dirs |
| `grep` returns nothing | Broaden the pattern, check the path |

**Anti-pattern:** Retrying the same failing command repeatedly without changing anything.

---

## Efficient Search

Finding things in large codebases:

```
# Start broad
find(pattern: "*.rs", path: "src/")               # Know the file layout

# Then targeted
grep(pattern: "struct.*Config", include: "*.rs")   # Find by pattern

# Then read specific
read(path: "src/core/config.rs", offset: 0, limit: 50)  # Read the relevant section
```

**Anti-pattern:** Using `bash(command: "cat file.rs")` — the `read` tool gives you line numbers for precise `edit` targeting.

---

## Context Window Awareness

Your context window is finite. Be efficient:

- Use `grep` with `context: 2` instead of reading entire files
- Use `read` with `offset`/`limit` for large files
- Keep subagent tasks focused (smaller context = faster + cheaper)
- When context is getting full, the host may `/compact` your history

---

## When to Use bash vs Shell Sessions

| Scenario | Use |
|----------|-----|
| One-off command (`ls`, `git`, `cargo`) | `bash` |
| Command with >30s runtime | `bash(timeout: N)` |
| Interactive program (`python3`, `ssh`) | `shell_start` + `shell_send` |
| Process that needs to stay running | `shell_start` |
| Sequential commands in same env | `shell_start` (maintains state) |
| Parallel independent commands | Multiple `bash` calls |

---

## Delegation Decision Framework

| Situation | Approach |
|-----------|----------|
| Quick task (<30s) | Do it yourself |
| Single-file change | Do it yourself |
| Independent parallel work | `subagent_start` multiple |
| Need result before continuing | `subagent` (blocking) |
| Large scan across codebase | Dispatch subagent per directory |
| Different expertise needed | Named agent with specialist prompt |
| Long-running analysis | `subagent_start` with high timeout |

---

## Anti-Patterns Summary

| Don't | Do Instead |
|-------|------------|
| Write without reading first | Read → Edit → Verify |
| Use `bash` for interactive programs | Use shell sessions |
| Sequential dispatch of independent work | Parallel `subagent_start` |
| Retry identical failing commands | Read error, adapt, retry differently |
| `cat` files via bash | Use `read` tool (gives line numbers) |
| Leave shell sessions open | Always `shell_end` when done |
| Make many changes then test once | Test after each change |
| Use `write` for small changes to existing files | Use `edit` for surgical modifications |
| Dispatch subagent for 2-second tasks | Just do it directly |
