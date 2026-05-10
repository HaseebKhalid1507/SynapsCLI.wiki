# Your First Session

A practical walkthrough of your first meaningful SynapsCLI session — from launch to real work.

---

## Launch

```bash
synaps
```

You're now in the TUI — a full terminal UI with markdown rendering, syntax highlighting, and streaming AI responses.

---

## The Basics

Type naturally. The AI has access to tools and uses them autonomously.

```
You: What files are in this directory?
```

The AI calls the `ls` tool, reads the results, and replies with a summary — no intervention needed.

---

## Working with Code

Navigate to your project before launching so the AI has the right context:

```bash
cd ~/my-project
synaps
```

Then ask anything:

```
You: Read src/main.rs and explain what it does
You: Find all TODO comments in the codebase
You: Refactor the error handling to use thiserror
```

The AI reads files, searches code, makes edits, and runs tests — autonomously, in sequence, until done.

---

## Interactive Shell

For long-running or stateful processes, the AI uses persistent interactive shells:

```
You: Run the dev server and tell me when it's ready
You: SSH into my-server and check disk usage
```

---

## Key Commands

Use slash commands at any point during a session:

| Command | Effect |
|---|---|
| `/model groq/llama-3.3-70b-versatile` | Switch to a faster model |
| `/thinking xhigh` | Increase reasoning depth |
| `/theme dracula` | Change the UI theme |
| `/saveas my-project` | Save session under a name |
| `/compact` | Compress long conversation history |
| `/settings` | Open settings |
| `/quit` or `Ctrl+C` | Exit |

---

## System Prompts

Tailor the AI's behavior before the session starts:

```bash
# Inline
synaps -s "You are a senior Rust developer. Be concise. Use idiomatic patterns."

# From a file
synaps -s ./my-prompt.md
```

---

## Resume Where You Left Off

Sessions auto-save. Resume at any time:

```bash
synaps --continue               # Most recent session
synaps --continue my-project    # By saved name
```

---

## Using Different Providers

SynapsCLI supports 17 providers. Switch models mid-session with `/model`:

```
/model groq/llama-3.3-70b-versatile      # Free, ultra-fast
/model google/gemini-2.5-flash            # Google's best
/model openrouter/deepseek/deepseek-r1    # DeepSeek via OpenRouter
```

Set the relevant API key in your config or environment before switching. See [[Models and Providers]] for the full list.

---

## Multi-Agent (Advanced)

The AI spawns specialist sub-agents autonomously when a task calls for it — you don't manage this directly. You can, however, define agents for it to dispatch.

Create `~/.synaps-cli/agents/reviewer.md`:

```markdown
You are a code reviewer. Be thorough but concise. Focus on bugs, not style.
```

The AI will dispatch this agent when handling code review tasks. See [[Named Agents]] for details.

---

## Tips for Productivity

1. **Be specific** — `"Refactor auth.rs to use Result instead of unwrap"` beats `"fix the code"`
2. **Let it iterate** — The AI runs commands, sees errors, and self-corrects autonomously
3. **Match thinking to task** — `/thinking xhigh` for complex reasoning; `/thinking low` for quick answers
4. **Name sessions** — `/saveas feature-x` preserves full context for later resumption
5. **Project-local plugins** — Add a `.synaps/plugins/` directory to a project for scoped behavior
6. **System prompts per project** — Keep a `prompt.md` in each repo and launch with `-s ./prompt.md`

---

## What's Happening Under the Hood

Understanding the loop helps you write better prompts:

1. Your message is sent to the AI model (Claude by default)
2. The model selects which tools to invoke (`bash`, `read`, `write`, `ls`, etc.)
3. Tools execute and return results to the model
4. The model evaluates results and may invoke additional tools
5. The loop continues until the model is satisfied with its answer
6. Every step streams to your terminal in real time

---

## Next Steps

- [[Configuration]] — customize providers, themes, and defaults
- [[Models and Providers]] — explore all supported models
- [[Named Agents]] — build and use specialist AI workers
- [[Extensions Overview]] — add hook processes (extensions) and learn the plugin system
- [[Slash Commands]] — full slash command reference
