# CLI Reference

Complete reference for the `synaps` binary.

## Usage

```
synaps [OPTIONS] [COMMAND]
```

---

## Global Options

| Option | Description |
|--------|-------------|
| `--profile <PROFILE>` | Use a named profile — reads from `~/.synaps-cli/<profile>/config` |
| `--continue [NAME_OR_ID]` | Resume a previous session (TUI only) — resolves: chain → name → partial ID |
| `-s, --system <PROMPT_OR_FILE>` | System prompt: inline string or path to a `.md` file (TUI only) |
| `--no-extensions` | Disable all extensions for this session |
| `-h, --help` | Print help |
| `-V, --version` | Print version |

---

## Commands

### `synaps` — TUI mode

Launch the interactive terminal UI. Default when no command is given.

```bash
synaps                                    # Default launch
synaps --continue                         # Resume last session
synaps --continue my-project              # Resume by name, chain, or partial ID
synaps -s "You are a Rust expert"         # Inline system prompt
synaps -s ./prompts/security-reviewer.md  # System prompt from file
synaps --profile work                     # Use work profile
synaps --no-extensions                    # Disable all plugins
```

---

### `synaps chat`

Headless mode with full engine support.

```bash
synaps chat                       # Interactive headless session
echo "explain monads" | synaps chat  # Piped input
```

Supports MCP, extensions, skills, sessions, compaction, and the event bus. Everything except the TUI.

---

### `synaps server`

WebSocket API server for external integrations.

```bash
synaps server   # Start on default port
```

Enforces token authentication (auto-generated or configured), origin validation, and message size caps.

---

### `synaps agent`

Headless autonomous worker managed by the watcher.

```bash
synaps agent   # Run as managed agent
```

> Not typically invoked directly. The watcher spawns and supervises these processes.

---

### `synaps watcher`

Agent supervisor daemon.

```bash
synaps watcher                  # Start the supervisor
synaps watcher status           # Show agent states
synaps watcher deploy <name>    # Start or restart a named agent
synaps watcher stop <name>      # Stop a named agent
synaps watcher logs <name>      # View agent logs
```

---

### `synaps rpc`

Line-delimited JSON-RPC server on stdin/stdout.

```bash
synaps rpc   # Start RPC mode
```

Protocol version 1. Designed for bridge integrations such as Slack and Discord bots.

---

### `synaps login`

OAuth PKCE authentication flow.

```bash
synaps login   # Authenticate with Claude Pro/Max
```

Opens a browser for OAuth. Stores tokens at `~/.synaps-cli/auth.json` (mode `0600`, file-locked).

---

### `synaps status`

Show account usage and rate limit reset times.

```bash
synaps status   # Print current usage stats
```

---

### `synaps send`

Push an event into a running session's inbox.

```bash
synaps send '{"type":"user_message","content":"check the logs"}'
```

Used by external systems — monitoring, cron jobs, webhooks — to trigger agent behavior programmatically.

---

## Environment Variables

### Core

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | Anthropic API key (alternative to OAuth login) |
| `SYNAPS_PROFILE` | Active profile name |
| `SYNAPS_BASE_DIR` | Override base directory (default: `~/.synaps-cli`) |
| `SYNAPS_DISABLE_PROJECT_PLUGINS` | Disable project-local plugin discovery |
| `SYNAPS_EXTENSIONS_TRACE` | Enable extension hook tracing |
| `SYNAPS_USAGE_LOG` | Log API usage statistics |

### Provider Keys

| Variable | Provider |
|----------|----------|
| `GROQ_API_KEY` | Groq |
| `CEREBRAS_API_KEY` | Cerebras |
| `NVIDIA_API_KEY` | NVIDIA NIM |
| `GOOGLE_API_KEY` | Google AI Studio |
| `OPENROUTER_API_KEY` | OpenRouter |
| `TOGETHER_API_KEY` | Together AI |
| `HF_TOKEN` | HuggingFace |
| `DEEPINFRA_API_KEY` | DeepInfra |
| `FIREWORKS_API_KEY` | Fireworks AI |
| `HYPERBOLIC_API_KEY` | Hyperbolic |
| `SCALEWAY_API_KEY` | Scaleway |
| `SILICONFLOW_API_KEY` | SiliconFlow |
| `SAMBANOVA_API_KEY` | SambaNova |

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Clean exit |
| `1` | Runtime error |

---

## Files and Directories

| Path | Purpose |
|------|---------|
| `~/.synaps-cli/config` | Configuration file |
| `~/.synaps-cli/auth.json` | OAuth tokens (`0600`) |
| `~/.synaps-cli/sessions/` | Session JSONL files |
| `~/.synaps-cli/chains/` | Chain bookmarks |
| `~/.synaps-cli/agents/` | Named agent definitions |
| `~/.synaps-cli/plugins/` | Global extension plugins |
| `~/.synaps-cli/watcher/` | Watcher agent directories |
| `./.synaps/plugins/` | Project-local plugins |
