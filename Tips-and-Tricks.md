# Tips & Tricks

Power-user techniques for getting 10× productivity out of SynapsCLI.

---

## Contents

- [Cost Optimization](#cost-optimization)
- [Speed Techniques](#speed-techniques)
- [Multi-Agent Patterns](#multi-agent-patterns)
- [Session Management](#session-management)
- [Plugin & Extension Power Moves](#plugin--extension-power-moves)
- [Terminal Tricks](#terminal-tricks)
- [Prompt Engineering](#prompt-engineering)
- [Integration Ideas](#integration-ideas)

---

## Cost Optimization

### Prompt Caching (Automatic)

SynapsCLI implements manual prompt cache management with a **~90% hit rate** (vs ~53% with auto-cache). Roughly 80% of your context is served from cache at 10% of the input token price. No configuration needed — it just works.

### Right-Size Your Model

| Task | Recommended Model | Why |
|------|-------------------|-----|
| Quick questions | `groq/llama-3.3-70b-versatile` | Free tier, very fast |
| Code review | `claude-sonnet-4-6` | Good capability-cost balance |
| Complex architecture | `claude-opus-4-7` + `/thinking xhigh` | Maximum reasoning depth |
| Simple edits | Any Haiku / small model | Lowest cost |

Switch mid-session without losing context:

```
/model groq/llama-3.3-70b-versatile
```

### Compact Aggressively

Every message in the conversation is re-sent as context on each turn. Long sessions get expensive fast. Run `/compact` when:

- You've finished a subtask and are starting something new
- The context bar at the bottom is getting full
- You're hitting provider rate limits

Compaction summarizes the conversation, starts a fresh session with that summary, and carries the most recent messages forward. Chain bookmarks auto-advance — you lose nothing.

### Token Budget Awareness

The status bar shows live context usage. When it fills:

| Option | When to Use |
|--------|-------------|
| `/compact` | You want continuity — summary is preserved |
| Start a fresh `synaps` session | Clean break, no carryover needed |
| `/chain my-project` then compact | Long-running project that will need multiple compactions |

See [[Sessions and Continuations]] for full compaction config (`compaction_threshold`, `compaction_keep_recent`, etc.).

---

## Speed Techniques

### Multi-line Input

`Shift+Enter` inserts a newline. Write structured, multi-step prompts in a single submission:

```
1. Read src/auth.rs
2. Find every call to unwrap()
3. Replace each with proper error propagation using thiserror
4. Run cargo test after each change and fix failures before moving on
```

Submitting a precise plan up front is faster than iterating one instruction at a time.

### Project System Prompts

Keep a `.synaps-system.md` in each project root and load it on startup:

```bash
synaps -s ./.synaps-system.md
```

Example for a Rust project:

```markdown
You are a senior Rust developer working in this repository. Conventions:
- Use thiserror for all error types
- Prefer &str over String in function parameters
- Write tests for every public function
- Run cargo clippy after any code change
```

This loads every session automatically without copy-pasting instructions.

### Tab Completion

Type `/` then `Tab` to cycle through all registered commands. Partial matches work:

| You type | Resolves to |
|----------|-------------|
| `/th` + `Tab` | `/thinking` |
| `/mo` + `Tab` | `/model` |
| `/co` + `Tab` | `/compact` |

Plugin-registered commands appear in the same completion list.

### History Navigation

`Up` / `Down` arrows cycle through your previous inputs. Useful for retrying a prompt with a small modification — retrieve it, edit in place, resubmit.

---

## Multi-Agent Patterns

### Parallel Code Review

Dispatch three reviewers simultaneously, each with a focused system prompt, and collect all results at once:

```
subagent_start(agent: "security",    task: "Audit the auth module for vulnerabilities") → sa_1
subagent_start(agent: "performance", task: "Identify hot paths and unnecessary allocations") → sa_2
subagent_start(agent: "style",       task: "Check for clippy warnings and style violations") → sa_3

subagent_collect(handle_id: "sa_1")
subagent_collect(handle_id: "sa_2")
subagent_collect(handle_id: "sa_3")
```

All three run in parallel. The parent synthesizes findings into one report.

### Research → Implement → Verify Pipeline

Chain agents sequentially so each builds on the previous output:

| Step | Agent | Task |
|------|-------|------|
| 1 | `researcher` | Survey the problem space, summarize tradeoffs |
| 2 | `implementer` | Build based on the research findings |
| 3 | `validator` | Write tests, run them, report failures |

### Large Codebase Scanning

Instead of one agent doing sequential `grep` calls across thousands of files, dispatch subagents to scan different directories in parallel:

```
subagent_start(agent: "scanner", task: "Find all uses of deprecated_fn() in src/api/")     → sa_1
subagent_start(agent: "scanner", task: "Find all uses of deprecated_fn() in src/core/")    → sa_2
subagent_start(agent: "scanner", task: "Find all uses of deprecated_fn() in src/runtime/") → sa_3
```

Collect results, merge, act. Order-of-magnitude faster on large repos.

See [[Subagents]] for the full dispatch API and [[Named Agents]] for defining specialist agents.

---

## Session Management

### Name Everything Important

```
/saveas feature-auth-refactor
```

Three weeks from now, `synaps --continue feature-auth-refactor` drops you back in with full context. Unnamed sessions are resumable but harder to find in `/sessions`.

### Chain Long Projects

A chain bookmark auto-advances every time you compact, so `--continue` always lands at the latest session:

```
/chain my-startup
```

```bash
# Always resumes the latest session in the chain
synaps --continue my-startup
```

```
Session A → /compact → Session B → /compact → Session C
   ↑                      ↑                      ↑
my-startup            my-startup            my-startup
            (bookmark auto-advances each time)
```

### Profile Separation

Keep work and personal sessions, keys, and configs fully isolated:

```bash
SYNAPS_PROFILE=work     synaps   # ~/.synaps-cli/work/config
SYNAPS_PROFILE=personal synaps   # ~/.synaps-cli/personal/config
```

Each profile has its own API keys, default model, theme, and session store. No cross-contamination.

---

## Plugin & Extension Power Moves

### Context Injection

An extension with the `privacy.llm_content` permission can prepend dynamic context before every LLM request using the `before_message` hook. Useful things to inject:

- Current git branch and the last 3 commit messages
- `package.json` / `Cargo.toml` name and version
- Running service status or recent error logs
- Current UTC time (for time-aware responses)

The model always has fresh context without you typing it manually.

### Safety Rails

An extension with `tools.intercept` and `before_tool_call` can enforce policies on every shell command:

| Policy | How |
|--------|-----|
| Block `rm -rf` and similar | Return `{"action": "block"}` |
| Require confirmation for writes outside the project dir | Return `{"action": "confirm", "message": "Write outside project root?"}` |
| Audit all `bash` calls to a log file | Write to disk, then return `{"action": "allow"}` |
| Rate-limit expensive operations | Track call frequency, block if threshold exceeded |

This runs transparently — the AI never knows a check happened unless the call is blocked or confirmed.

### Custom Tools

Register domain-specific tools via the `tools.register` permission declared in your plugin's `extension:{}` block in `plugin.json`. The AI can then call them natively as part of its tool loop:

| Example Tool | What It Does |
|---|---|
| `query_db(sql)` | Run a query against your local dev database with schema awareness |
| `deploy(service, env)` | Trigger a deployment through your CI/CD API |
| `create_ticket(title, body)` | Open a Jira or Linear issue and return the URL |
| `run_benchmark(fn_name)` | Execute a specific criterion benchmark and return results |

See [[Writing an Extension]] and [[Extension Hooks and Permissions]] for implementation details.

---

## Terminal Tricks

### `Ctrl+O` — Toggle Full Output

Tool outputs that exceed the display limit are truncated by default. `Ctrl+O` toggles full display — useful when you need to inspect a long file read, test output, or bash result without leaving the TUI.

### Mouse Selection and Paste

| Action | Effect |
|--------|--------|
| Left-click + drag | Select text in the output |
| Right-click (with selection active) | Copy selection to clipboard |
| Right-click (nothing selected) | Paste from clipboard into input |

Works in most modern terminals (iTerm2, Ghostty, WezTerm, kitty, Windows Terminal).

### Scrolling

| Input | Scroll Amount |
|-------|---------------|
| `Shift+Up` | 1 line up |
| `Shift+Down` | 1 line down |
| Mouse scroll wheel | 3 lines per tick |

### Custom Keybinds

Bind frequently used commands to function keys in `~/.synaps-cli/config`:

```ini
keybind.F5 = /compact
keybind.F6 = /thinking xhigh
sidecar_toggle_key = F8
```

Run `/keybinds` inside any session to see all active bindings, including those registered by loaded plugins.

---

## Prompt Engineering

### Be Specific

| ❌ Vague | ✅ Actionable |
|----------|--------------|
| "Fix the code" | "In `src/auth.rs`, `validate_token()` panics on expired tokens. Refactor it to return `Result<Token, AuthError>` and propagate the error to callers." |
| "Make it faster" | "The `process_batch()` function in `src/pipeline.rs` allocates a new `Vec` on every iteration. Eliminate the allocation." |
| "Add tests" | "Write unit tests for every public function in `src/parser.rs`. Use `rstest` for parameterized cases." |

The more context you give, the fewer clarifying round-trips the AI makes.

### Let It Iterate

Don't micro-manage the tool loop. Describe the **outcome**, not the steps:

| ❌ Step-by-step | ✅ Outcome-focused |
|----------------|-------------------|
| "Read file X. Now grep for Y. Now edit line Z." | "Find and fix all SQL injection vulnerabilities in the API route handlers." |

The AI handles reading, searching, editing, re-testing, and fixing autonomously. Interrupting the loop with step-by-step instructions slows it down and breaks its reasoning.

### Use Thinking for Hard Problems

For complex debugging, architecture decisions, or multi-file refactors, enable deeper reasoning:

```
/thinking xhigh
```

Then describe the problem in full. The model will reason through tradeoffs before acting. For quick edits, drop back to `/thinking low` to save tokens.

See [[Thinking Configuration]] for the full level reference and API behavior.

### Skills for Complex Workflows

If your session has a skill loaded (via `load_skill`), reference it directly:

```
load_skill(skill: "test-driven-development")
```

Then: "Add a user registration endpoint." The AI writes failing tests first, then implements until they pass — without you specifying the TDD loop each time.

---

## Integration Ideas

### Git Hook — Pre-commit Review

```bash
#!/usr/bin/env bash
# .git/hooks/pre-commit

DIFF=$(git diff --cached)
if [ -z "$DIFF" ]; then exit 0; fi

echo "$DIFF" | synaps chat <<< "Review these staged changes for bugs or security issues. Be brief." | head -60
```

### CI/CD — Test Failure Triage

```bash
# In your CI pipeline, after a test failure:
synaps chat <<< "These tests failed in CI. Explain the root cause and suggest a fix:

$(cat test-output.log)" > triage.md

# Post triage.md as a PR comment, Slack message, etc.
```

### Cron — Daily Health Check

```bash
# crontab -e
0 9 * * 1-5 synaps chat <<< "Run health checks on all services and summarize results" \
  >> ~/.synaps-cli/health-log.txt
```

### Shell Alias — Quick One-Shot

```bash
# ~/.bashrc or ~/.zshrc
alias ask='synaps chat <<<'

# Usage:
ask "What does SIGPIPE mean and when does it happen?"
ask "Write a one-liner to find files modified in the last 24 hours"
```

---

## See Also

- [[Slash Commands]] — complete command reference
- [[Keyboard Shortcuts]] — complete keybind reference
- [[Sessions and Continuations]] — compaction and chain details
- [[Subagents]] — full multi-agent dispatch API
- [[Named Agents]] — creating reusable specialist agents
- [[Extensions Overview]] — hooks, permissions, and the extension model
- [[Models and Providers]] — choosing and switching models
- [[Thinking Configuration]] — reasoning depth settings
