# FAQ & Troubleshooting

## Frequently Asked Questions

- [Is SynapsCLI free?](#is-synaps-cli-free)
- [Does my data stay local?](#does-my-data-stay-local)
- [Can I use it without Claude/Anthropic?](#can-i-use-it-without-claudeanthropic)
- [What's the difference between SynapsCLI and Claude Code?](#whats-the-difference-between-synaps-cli-and-claude-code)
- [What's the difference vs Cursor/Aider?](#whats-the-difference-vs-cursoraider)
- [Can subagents call other subagents?](#can-subagents-call-other-subagents)
- [How do I reduce costs?](#how-do-i-reduce-costs)
- [Can I use local models (Ollama)?](#can-i-use-local-models-ollama)
- [Where are sessions stored?](#where-are-sessions-stored)

---

### Is SynapsCLI free?

SynapsCLI itself is free and open-source (Apache 2.0). You need an API key or subscription for your chosen model provider. Some providers — Groq, Cerebras, NVIDIA NIM — offer free tiers.

---

### Does my data stay local?

Yes. All session data, configuration, and history live on your machine at `~/.synaps-cli/`. The only external communication is to your chosen model provider's API. No telemetry, no analytics, no cloud sync.

---

### Can I use it without Claude/Anthropic?

Yes. SynapsCLI supports 17 providers. Set any provider's API key and switch models:

```bash
export GROQ_API_KEY="gsk_..."
synaps
# then inside the TUI:
/model groq/llama-3.3-70b-versatile
```

---

### What's the difference between SynapsCLI and Claude Code?

| | SynapsCLI | Claude Code |
|---|---|---|
| **Language** | Rust — single binary, <100 ms start | TypeScript (Node.js) |
| **Models** | 17 providers, 55+ models | Claude only |
| **Multi-agent** | Named agents, subagents, watcher daemon | Single agent |
| **Extensions** | Full hook system (block, modify, inject) | MCP only |
| **Sessions** | Persistent, resumable, chainable | Per-conversation |
| **Autonomy** | Watcher daemon for unattended work | Interactive only |
| **License** | Apache 2.0 | Proprietary |

---

### What's the difference vs Cursor/Aider?

| Tool | Category | Focus |
|---|---|---|
| **Cursor** | IDE | Editor-first; SynapsCLI is more natural if you live in the terminal |
| **Aider** | CLI (Python) | Single-model, git-centric; no multi-agent or extension system |
| **SynapsCLI** | Terminal runtime (Rust) | Multi-agent orchestration, persistent sessions, WebSocket/RPC/Event Bus integration |

---

### Can subagents call other subagents?

No. Recursion is intentionally blocked to prevent infinite spawn loops. The parent agent orchestrates; subagents execute.

---

### How do I reduce costs?

1. **Prompt caching** — automatic, no config needed; ~90% hit rate on eligible requests
2. **`/compact`** — compresses history when context grows large
3. **Cheaper models** — `/model groq/llama-3.3-70b-versatile` (free tier available)
4. **Lower thinking** — `/thinking low` for quick tasks
5. **Monitor spend** — watch the cost display in the status bar

---

### Can I use local models (Ollama)?

Yes. Set the local provider URL in `~/.synaps-cli/config`:

```toml
provider.local.url = http://localhost:11434/v1
```

Then switch to it:

```
/model local/llama3
```

> **Note:** Local models may not support tool/function calling. SynapsCLI works best with models that handle function calling natively.

---

### Where are sessions stored?

`~/.synaps-cli/sessions/*.jsonl` — one JSONL file per session. Files are human-readable and can be processed with standard tools:

```bash
jq '.' ~/.synaps-cli/sessions/<session-id>.jsonl
```

---

## Troubleshooting

| Symptom | Jump to |
|---|---|
| `No API key found` / auth error | [Authentication error](#no-api-key-found--authentication-error) |
| `Model not found` / provider error | [Model not found](#model-not-found--provider-errors) |
| Extensions silently missing | [Extensions not loading](#extensions-not-loading) |
| Slow / high latency responses | [High latency](#high-latency--slow-responses) |
| `--continue` can't find session | [Session won't resume](#session-wont-resume) |
| Shell hangs or garbled output | [PTY/shell issues](#ptyshell-issues) |
| Build from source fails | [Build errors](#build-from-source-fails) |
| Unexpected memory usage | [High memory usage](#high-memory-usage) |
| Spending more than expected | [Cost seems too high](#cost-seems-too-high) |

---

### "No API key found" / Authentication error

**Symptom:** Error on first message about missing authentication.

**Fix:** Provide credentials via one of:

```bash
synaps login                           # OAuth — for Claude Pro/Max subscribers
export ANTHROPIC_API_KEY="sk-ant-..."  # Direct API key
export GROQ_API_KEY="gsk_..."          # Alternative provider
```

---

### "Model not found" / Provider errors

**Symptom:** Error when switching models or on startup.

**Fix:**

1. Verify the model ID — run `/models` inside the TUI to browse all available models
2. Confirm the provider key is set — check your environment or `~/.synaps-cli/config`
3. Test reachability — `/ping` shows which providers are currently accessible

---

### Extensions not loading

**Symptom:** Expected extension hook behavior is absent with no visible error.

**Fix:**

1. Confirm the extension path: `~/.synaps-cli/plugins/{name}/.synaps-plugin/plugin.json`
2. Validate the manifest:
   ```bash
   cat ~/.synaps-cli/plugins/{name}/.synaps-plugin/plugin.json | python3 -m json.tool
   ```
3. Check extension status inside the TUI: `/extensions`
4. Enable trace logging:
   ```bash
   SYNAPS_EXTENSIONS_TRACE=1 synaps
   ```
5. Confirm you did not launch with `--no-extensions` (note: this disables extension hook processes only — plugin-provided skills, keybinds, and commands still load)

---

### High latency / slow responses

**Symptom:** Long pauses before streaming begins.

**Fix:**

- **Hooks** — each hook call is synchronous and adds latency; disable suspect extensions to isolate
- **Provider** — Groq and Cerebras are generally faster than Anthropic for simple tasks; switch with `/model`
- **Thinking level** — reduce with `/thinking low`
- **Network** — run `/ping` to measure per-provider latency from your machine

---

### Session won't resume

**Symptom:** `synaps --continue` reports no session found.

**Fix:**

- List available sessions: `/sessions`
- `--continue` resolves in this order: **chain name → session name → partial ID**
- Verify the file exists on disk: `ls ~/.synaps-cli/sessions/`

---

### PTY/shell issues

**Symptom:** Interactive shell hangs or produces garbled output.

**Fix:**

- SynapsCLI uses `portable-pty` + `setsid()` for clean TTY handling; hangs are uncommon
- If a shell tool session is stuck, instruct the AI to call `shell_end` to close it
- If shell state is unrecoverable, restart SynapsCLI — in-progress sessions are persisted and resumable

---

### Build from source fails

**Symptom:** Compilation errors when running `cargo build`.

**Fix:**

```bash
rustup update                        # Requires Rust 1.80+
cargo clean && cargo build --release # Clean rebuild
```

On Linux, ensure system dependencies are present:

```bash
# Debian/Ubuntu
sudo apt install pkg-config libssl-dev

# Fedora/RHEL
sudo dnf install pkg-config openssl-devel
```

---

### High memory usage

**Symptom:** SynapsCLI consuming more RAM than expected.

**Fix:**

- Long sessions accumulate message history in memory — run `/compact` to compress it
- Set `max_tool_output` in config to cap large tool outputs before they enter the history
- Multi-subagent sessions temporarily use more memory while subagents are alive; this reclaims on completion

---

### Cost seems too high

**Symptom:** API spend is higher than expected.

**Fix:**

| Action | Effect |
|---|---|
| `synaps status` | Shows current account usage |
| `/compact` | Shortens context — cheaper requests immediately |
| `/thinking low` | Reduces reasoning tokens for simple tasks |
| `/model groq/llama-3.3-70b-versatile` | Switches to a free-tier model |
| Check status bar | Per-session cost shown in real time |

> **Note:** Prompt caching saves ~80% on cache-hit requests and is applied automatically — no configuration required.

---

*Something not covered here? Open an issue or start a discussion on the [SynapsCLI repository](../../issues).*
