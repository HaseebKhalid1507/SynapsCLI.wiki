# Named Agents

Named agents are reusable AI specialists you define once and dispatch on demand. Each agent runs in its own isolated context with its own personality, model, and tool access.

---

## What Is a Named Agent?

A named agent is a Markdown file at `~/.synaps-cli/agents/{name}.md` containing a system prompt — the agent's personality and instructions. When dispatched via the `subagent` tool, it gets a fresh runtime and context window entirely separate from the caller.

---

## Creating an Agent

Create a Markdown file at `~/.synaps-cli/agents/{name}.md`:

```markdown
---
model: claude-sonnet-4-6
---

You are a code reviewer specializing in Rust. You focus on:
- Memory safety issues
- Performance anti-patterns
- Idiomatic Rust style
- Error handling best practices

When reviewing code, be direct and specific. Point to exact lines. Suggest fixes.
```

### Frontmatter Fields

Frontmatter is optional. All fields can be omitted.

| Field   | Type     | Description                              |
|---------|----------|------------------------------------------|
| `model` | `string` | Override the default model for this agent |

The document body (everything after the frontmatter) is used verbatim as the system prompt.

---

## Dispatching an Agent

The orchestrating AI dispatches agents using the `subagent` tool.

**Basic dispatch:**
```
subagent(agent: "my-agent", task: "Review this function for issues: ...")
```

**With overrides:**
```
subagent(agent: "my-agent", task: "...", model: "claude-opus-4-7", timeout: 120)
```

---

## Agent Resolution Order

When an agent name is provided, SynapsCLI resolves it as follows:

| Priority | Condition               | Resolution                                                      |
|----------|-------------------------|-----------------------------------------------------------------|
| 1        | Name contains `/`       | Treated as a direct file path — read from disk as-is            |
| 2        | Name contains `:`       | Plugin-namespaced lookup (see below)                            |
| 3        | Bare name               | `~/.synaps-cli/agents/{name}.md`                                |

---

## Plugin-Namespaced Agents

Plugins can ship their own agents. Reference them with `plugin:agent` syntax:

```
subagent(agent: "dev-tools:sage", task: "...")
```

**Resolution path:**
```
~/.synaps-cli/plugins/{plugin}/skills/*/agents/{agent}.md
```

---

## Constraints

Subagents run in a sandboxed context. Key restrictions:

| Capability                | Orchestrator | Subagent |
|---------------------------|:------------:|:--------:|
| `bash`, `read`, `write`, `edit` | ✅       | ✅       |
| `grep`, `find`, `ls`, `shell_*` | ✅       | ✅       |
| `connect_mcp_server`      | ✅           | ❌       |
| `load_skill`              | ✅           | ❌       |
| `watcher_exit`            | ✅           | ❌       |
| Dispatch subagents        | ✅           | ❌       |

- **No recursion.** Subagents cannot dispatch their own subagents.
- **Isolated context.** Each subagent starts with a clean context window — no history from the parent session.
- **Default timeout:** 300 seconds (5 minutes). Override per-call with `timeout: N`.

---

## Example Agents

### Security Reviewer

`~/.synaps-cli/agents/security.md`
```markdown
You are a security-focused code reviewer. Look for:
- Injection vulnerabilities (SQL, command, path traversal)
- Authentication/authorization flaws
- Secrets in source code
- Unsafe deserialization
- SSRF, XSS, CSRF patterns

Report findings with severity (Critical/High/Medium/Low), affected code, and remediation steps.
```

### Documentation Writer

`~/.synaps-cli/agents/docs.md`
```markdown
You are a technical documentation specialist. Write clear, accurate docs.
Use examples. No marketing fluff. Structure with headers and tables for scanability.
```

---

## Multi-Agent Patterns

The orchestrating AI can dispatch multiple agents concurrently and synthesize their results.

| Pattern       | Example setup                                                                 |
|---------------|-------------------------------------------------------------------------------|
| **Review**    | `security` + `performance` + `style` agents each review the same code        |
| **Research**  | Multiple agents explore different aspects or sources in parallel              |
| **Pipeline**  | Agent 1 analyzes → Agent 2 implements → Agent 3 validates                     |

The parent session collects all responses and combines them into a unified result. Parallelism is limited only by model rate limits and the `timeout` setting.
