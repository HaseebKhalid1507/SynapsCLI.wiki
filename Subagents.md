# Subagents

Subagents are SynapsCLI's multi-agent orchestration system. The primary AI can spawn specialist workers that run in parallel, each with its own context window, personality, and tool access.

---

## Overview

When the AI in your session needs specialist help, it dispatches a subagent — a fresh runtime isolated from the parent's context. The parent agent can block until the subagent returns, or continue working while it runs in the background.

---

## Dispatch Modes

### One-Shot (Blocking)

`subagent` dispatches and blocks until the result is returned.

```
subagent(agent: "spike", task: "Refactor the error handling in src/main.rs")
```

### Reactive (Non-Blocking)

Start a subagent in the background and interact with it while it runs.

```
subagent_start(agent: "chrollo", task: "Deep analysis of the codebase architecture")
→ returns handle_id: "sa_1"

subagent_status(handle_id: "sa_1")
subagent_steer(handle_id: "sa_1", message: "Focus on the runtime module")
subagent_collect(handle_id: "sa_1")
```

#### Reactive Tools

| Tool | Purpose |
|---|---|
| `subagent_start` | Dispatch a background agent — returns a `handle_id` |
| `subagent_status` | Poll status (`running` / `finished` / `timed_out` / `failed`) and partial output |
| `subagent_steer` | Inject guidance into a running agent |
| `subagent_collect` | Get the final result (non-blocking poll) |
| `subagent_resume` | Resume a finished or timed-out agent with new instructions |

---

## Parameters

| Parameter | Type | Required | Default | Notes |
|---|---|---|---|---|
| `task` | string | ✓ | — | What the agent should do |
| `agent` | string | * | — | Named agent from `~/.synaps-cli/agents/` |
| `system_prompt` | string | * | — | Inline system prompt — alternative to `agent` |
| `model` | string | | `claude-sonnet-4-6` | Override the model for this subagent |
| `timeout` | integer | | `300` | Seconds before the agent times out |

\* Either `agent` or `system_prompt` is required — not both.

---

## Tool Access

Subagents run with a restricted tool set. Recursion and session-level tools are not available.

**Available**

| Category | Tools |
|---|---|
| Filesystem | `read`, `write`, `edit`, `grep`, `find`, `ls` |
| Shell | `bash`, `shell_start`, `shell_send`, `shell_end` |

**Not Available**

| Tool | Reason |
|---|---|
| `subagent` | No recursive spawning |
| `connect_mcp_server` | Session-scoped — parent only |
| `load_skill` | Session-scoped — parent only |
| `watcher_exit` | Session-scoped — parent only |

---

## Parallel Dispatch

Multiple subagents can run simultaneously. Dispatch all, then collect results as they finish.

```
subagent_start(agent: "security",    task: "Audit auth module")      → sa_1
subagent_start(agent: "performance", task: "Profile hot paths")      → sa_2
subagent_start(agent: "docs",        task: "Generate API reference") → sa_3

# All three run in parallel
subagent_collect(handle_id: "sa_1")
subagent_collect(handle_id: "sa_2")
subagent_collect(handle_id: "sa_3")
```

---

## Steering Mid-Run

If a subagent goes off-track, send a correction without stopping it.

```
subagent_steer(
  handle_id: "sa_1",
  message: "Skip the test files, focus only on production code"
)
```

The agent receives this as a mid-run message and adjusts its behavior immediately.

---

## Resuming

Resume a timed-out or finished agent with full conversation history preserved.

```
subagent_resume(
  handle_id: "sa_1",
  instructions: "Continue from where you left off, also check the config module"
)
→ returns new handle_id: "sa_4"
```

`subagent_resume` returns a new `handle_id`. The original handle becomes inactive.

---

## TUI Panel

Active and completed subagents appear in a dedicated panel showing:

- Agent name
- Status — `running` / `finished` / `timed_out` / `failed`
- Elapsed duration
- Task preview

---

## Use Cases

| Scenario | Pattern |
|---|---|
| Code review | Dispatch security, performance, and style reviewers in parallel |
| Research | Multiple agents investigating different angles simultaneously |
| Large refactors | One agent per module, orchestrated by the parent |
| Test + implement | One agent writes tests while another implements the feature |
| Documentation | Specialist writers for different sections, merged by the parent |
