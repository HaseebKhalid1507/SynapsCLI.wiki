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
synaps chat                                          # Interactive headless session
echo "explain monads" | synaps chat                  # Piped input
synaps chat --continue                               # Resume last session
synaps chat --continue my-project                    # Resume named session
synaps chat --system "You are a security auditor"    # Inline system prompt
synaps chat --system ./prompts/auditor.md            # System prompt from file
synaps chat --agent deploy-bot                       # Load named agent prompt
synaps chat --profile work                           # Use named profile
synaps chat --no-extensions                          # Disable all extensions
```

| Flag | Short | Description |
|------|-------|-------------|
| `--continue [NAME_OR_ID]` | `-c` | Resume a previous session |
| `--system <PROMPT_OR_FILE>` | `-s` | System prompt: inline string or path to a `.md` file |
| `--agent <NAME>` | `-a` | Load a named agent prompt from `~/.synaps-cli/agents/` |
| `--profile <PROFILE>` | — | Use a named profile |
| `--no-extensions` | — | Disable all extensions for this session |

Supports MCP, extensions, skills, sessions, compaction, and the event bus. Everything except the TUI.

---

### `synaps server`

WebSocket API server for external integrations. Defaults to `127.0.0.1:3145`.

```bash
synaps server                                        # Start on default host/port
synaps server --port 8080                            # Custom port
synaps server --host 0.0.0.0 --port 3145            # Bind to all interfaces
synaps server --token mySecret                       # Override config token
synaps server --token ""                             # Disable authentication
synaps server --allowed-origins "https://app.example.com,https://dash.example.com"
synaps server --auto-approve-confirms                # Skip tool confirmations
synaps server --system "You are a support agent"     # System prompt
synaps server --continue my-project                  # Resume a session
```

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--port <PORT>` | — | `3145` | Port to listen on |
| `--host <HOST>` | — | `127.0.0.1` | Host/interface to bind |
| `--token <STRING>` | — | *(from config)* | Override auth token; pass `""` to disable auth |
| `--auto-approve-confirms` | — | — | Skip tool confirmation prompts |
| `--allowed-origins <STRING>` | — | — | Comma-separated list of allowed CORS origins |
| `--system <PROMPT_OR_FILE>` | `-s` | — | System prompt: inline string or path to a `.md` file |
| `--continue [NAME_OR_ID]` | — | — | Resume a previous session |

Enforces token authentication (auto-generated or configured), origin validation, and message size caps.

---

### `synaps agent`

Headless autonomous worker managed by the watcher.

```bash
synaps agent --config ./agents/monitor/agent.toml
synaps agent --config ./agents/deploy-bot/agent.toml --trigger-context "manual start"
```

| Flag | Description |
|------|-------------|
| `--config <PATH>` | *(required)* Path to the agent's `agent.toml` config file |
| `--trigger-context <STRING>` | Reason string passed to the agent at startup (default: `"manual start"`) |

> Not typically invoked directly. The watcher spawns and supervises these processes.

---

### `synaps watcher`

Agent supervisor daemon.

```bash
synaps watcher run                           # Start the watcher daemon (foreground)
synaps watcher init my-agent                 # Initialize a new agent directory
synaps watcher list                          # List all configured agents
synaps watcher once my-agent                 # Run an agent once and exit
synaps watcher status                        # Show all agent states
synaps watcher status my-agent               # Show detailed single-agent view
synaps watcher logs my-agent                 # View agent logs
synaps watcher logs my-agent --follow        # Follow (tail) agent logs live
synaps watcher logs my-agent --session 3     # Logs for a specific session number
synaps watcher logs my-agent --last 50       # Show last N log lines
```

| Subcommand | Description |
|------------|-------------|
| `run` | Start the watcher daemon in the foreground |
| `init <name>` | Initialize a new agent directory scaffold |
| `list` | List all configured agents and their current state |
| `once <name>` | Run a named agent once and exit (no restart) |
| `status [name]` | Show all agent states; pass a name for a detailed single-agent view |
| `logs <name>` | View agent logs |

**`logs` flags:**

| Flag | Short | Description |
|------|-------|-------------|
| `--follow` | `-f` | Follow (tail) logs live |
| `--session <N>` | — | Show logs for a specific session number |
| `--last <N>` | — | Show last N log lines |

---

### `synaps rpc`

Line-delimited JSON-RPC server on stdin/stdout.

```bash
synaps rpc                                        # Start RPC mode
synaps rpc --model claude-3-5-sonnet              # Use a specific model
synaps rpc --profile work                         # Use named profile
synaps rpc --system "You are a triage bot"        # System prompt
synaps rpc --continue last-incident               # Resume a session
```

| Flag | Short | Description |
|------|-------|-------------|
| `--model <MODEL>` | `-m` | Model to use for this session |
| `--profile <PROFILE>` | — | Use a named profile |
| `--system <PROMPT_OR_FILE>` | `-s` | System prompt: inline string or path to a `.md` file |
| `--continue [NAME_OR_ID]` | — | Resume a previous session |

Protocol version 1. Designed for bridge integrations such as Slack and Discord bots.

---

### `synaps completions`

Generate shell completion scripts.

```bash
synaps completions bash    # Bash completions
synaps completions zsh     # Zsh completions
synaps completions fish    # Fish completions
synaps completions elvish  # Elvish completions
synaps completions powershell
```

Output the script and source it from your shell profile. Example for zsh:

```bash
synaps completions zsh > ~/.zsh/completions/_synaps
```

Supported shells: `bash`, `zsh`, `fish`, `elvish`, `powershell`.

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

Push a plain-text message into a running session's inbox.

```
synaps send <MESSAGE> [OPTIONS]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--source <STRING>` | `"cli"` | Label the event source |
| `--severity <STRING>` | `"medium"` | Event severity (`low`, `medium`, `high`, `critical`) |
| `--channel <CHANNEL>` | — | Target a specific channel |
| `--content-type <STRING>` | `"message"` | Content type tag |
| `--session <SESSION>` | — | Deliver to a specific session |
| `--broadcast` | — | Send to all active sessions |

```bash
synaps send "the website is down" --source uptime-kuma --severity high
synaps send "run daily health check"
synaps send "deploy failed" --broadcast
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
