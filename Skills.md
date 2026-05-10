# Skills

Skills are behavioral guidelines that shape how the AI approaches tasks. They are Markdown files loaded on demand via the `load_skill` tool — structured sets of instructions, checklists, and best practices that give the model a specific methodology for a specific kind of work.

Think of them as **mode switches**: loading a skill doesn't change the model, it changes how the model thinks about the problem.

---

## Built-in Skills

| Skill | When to Use |
|---|---|
| `planning-and-task-breakdown` | Break work into ordered, implementable tasks |
| `incremental-implementation` | Deliver multi-file changes incrementally |
| `security-review` | Security-focused code review |
| `code-review` | Structured multi-axis code review |
| `systematic-debugging` | Root-cause debugging when things break |
| `spec-driven-development` | Write specs before writing code |
| `test-driven-development` | Write failing tests first, then implement |
| `verification-before-completion` | Verify claims before marking a task done |
| `rust` | Rust development best practices |
| `black-box-engineering` | Multi-agent build pipeline with iterative refinement |
| `nvim-live` | Real-time collaborative editing through Neovim |

---

## Loading a Skill

The AI calls `load_skill` directly:

```
load_skill(skill: "systematic-debugging")
```

Skills can also be triggered by plugin keybinds:

```json
{ "key": "C-S-r", "action": "load_skill", "skill": "rust" }
```

> **Note:** `load_skill` is not available to subagents — only the top-level agent can load skills.

---

## Skill File Structure

| Location | Path |
|---|---|
| Built-in / user skill | `~/.synaps-cli/skills/{name}/SKILL.md` |
| Plugin-provided skill | `~/.synaps-cli/plugins/{plugin}/skills/{name}/SKILL.md` |

A skill is a plain Markdown file. There is no schema — write whatever guidelines are useful:

```markdown
# Systematic Debugging

## When to Use
- Tests fail unexpectedly
- Build breaks
- Behavior doesn't match expectations

## Process
1. Reproduce the issue
2. Gather evidence (logs, stack traces, output)
3. Form a hypothesis
4. Test with a minimal change
5. Verify the fix doesn't break other things
6. Document the root cause

## Anti-Patterns
- Don't shotgun changes
- Don't assume — verify
- Don't skip reproduction steps
```

---

## Creating a Custom Skill

**1. Create the skill directory:**

```bash
mkdir -p ~/.synaps-cli/skills/my-skill/
```

**2. Write `SKILL.md`:**

```markdown
# My Custom Skill

Guidelines for my specific workflow...
```

**3. Load it immediately — no restart required:**

```
load_skill(skill: "my-skill")
```

Custom skills are well-suited for team standards, project conventions, and personal workflows.

---

## Plugin-Provided Skills

Plugins can bundle skills alongside agents. Load them the same way:

```
load_skill(skill: "black-box-engineering")
```

When a plugin includes agents, its skills can incorporate those agents into the workflow. For example, `black-box-engineering` coordinates `sage`, `glitch`, `quinn`, `arbiter`, and `orchestrator` as part of its process.

---

## Constraints

| Constraint | Detail |
|---|---|
| Subagent access | `load_skill` is **not** available to subagents |
| Context cost | Each skill consumes tokens — load only what's relevant |
| Stacking | Loading multiple skills adds them; they don't replace each other |
| Persistence | Skills last for the session; there is no unload mechanism |

---

## Tips

- **Load early.** Add skills at the start of a session, before the main work begins.
- **Be specific.** `rust` is more useful than `code-review` for Rust work.
- **Pair with higher thinking levels.** Skills give the model more to reason about — higher thinking levels make better use of them.
- **Stack deliberately.** `spec-driven-development` + `test-driven-development` is a coherent combination; stacking unrelated skills adds noise.
