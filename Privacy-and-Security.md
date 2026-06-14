# Privacy & Security

SynapsCLI is a local-first application. Understanding its data model helps you make informed decisions about sensitive work.

## Data Flow

```
┌─────────────────────────────────────────────────────┐
│                YOUR MACHINE                           │
│                                                       │
│  ~/.synaps-cli/                                       │
│  ├── config (API keys, settings)     ← stays local   │
│  ├── auth.json (OAuth tokens)        ← stays local   │
│  ├── sessions/ (conversation JSONL)  ← stays local   │
│  ├── agents/ (system prompts)        ← stays local   │
│  └── plugins/ (extension code)       ← stays local   │
│                                                       │
│  synaps binary ──── HTTPS ────► Model Provider API   │
│                                  (Anthropic, Groq,    │
│                                   Google, etc.)       │
└─────────────────────────────────────────────────────┘
```

## What Stays Local

- All configuration and API keys
- Session history (full conversation JSONL files)
- Agent definitions and system prompts
- Extension code and plugin data
- MCP server configurations
- Chain bookmarks and session names

## What Goes to the Provider

- Your messages (sent to the model API for inference)
- Tool schemas (so the model knows what tools are available)
- System prompts (including loaded skills)
- Tool outputs (when they're part of the conversation)
- Thinking/reasoning content (generated and returned by the provider)

**SynapsCLI sends NO telemetry, analytics, or usage data anywhere.** The only network traffic is to your chosen model provider.

> **Local logging (opt-in):** The `telemetry` config key (`off` / `basic` / `full`, default `off`) enables *local-only* per-request logging to `~/.cache/synaps/api-log.jsonl` (mode 0600, rotated at 50 MB). This data never leaves your machine. `basic` records timing, token counts, and cost; `full` additionally records rate-limit headers and cache-diagnostic results. See [Config Reference](Config-Reference) for details.

## API Key Security

- Config file permissions: `0600` (owner read/write only)
- OAuth tokens stored in `auth.json` with file locking (`fs4`)
- Provider config keys are redacted in debug output
- Keys in environment variables are never logged

Verify permissions:

```bash
ls -la ~/.synaps-cli/config
# Should show: -rw------- (600)
```

Fix if needed:

```bash
chmod 600 ~/.synaps-cli/config
chmod 600 ~/.synaps-cli/auth.json
```

## Extension Security

Extensions are untrusted code running as child processes. SynapsCLI provides guardrails:

| Protection | How |
|---|---|
| Permission system | Extensions declare required permissions upfront |
| Fail-open on crash | Crashed extensions don't break your session |
| Validation | Unknown/reserved permissions rejected at load time |
| Isolation | Extensions are separate processes (no shared memory) |
| Audit trail | `SYNAPS_EXTENSIONS_TRACE=1` logs all hook activity |
| User override | Block any plugin bind: `keybind.F6 = disabled` |
| Global disable | `--no-extensions` flag |
| Project-local disable | `SYNAPS_DISABLE_PROJECT_PLUGINS=1` |

### Extension Trust Levels

```
/extensions trust list                  # See trust status of all extensions
/extensions trust enable <id>
/extensions trust disable <id> [reason]
```

## Server Mode Security

When running `synaps server`:

- Token authentication (auto-generated or configured)
- Origin header validation
- Message size limits (prevent memory exhaustion)
- `auto_approve` defaults to OFF (tool calls require confirmation)

## Best Practices

1. **Don't paste secrets into chat** — they'll be sent to the model provider and stored in session history
2. **Use environment variables for API keys** — not command-line arguments (visible in `ps`)
3. **Review project-local plugins** — `.synaps/plugins/` in cloned repos could contain malicious extensions
4. **Set `SYNAPS_DISABLE_PROJECT_PLUGINS=1`** when working in untrusted codebases
5. **Use profiles** for work/personal separation — different keys, different session stores
6. **Audit extensions** before installing — check what permissions they request
7. **Back up sessions** if they contain important context — they're just JSONL files

## Provider Privacy Policies

Each provider has its own data retention and training policies:

| Provider | Training on inputs? | Data retention |
|---|---|---|
| Anthropic (API) | No | 30-day safety, then deleted |
| Groq | No | Not stored post-inference |
| Google AI Studio | May use for improvement | Check current ToS |
| OpenRouter | Varies by underlying model | Check per-provider |
| Local (Ollama) | Never leaves your machine | None |

> **Check your provider's current policies** — these may have changed since this was written.

## Session Data

Sessions are stored as JSONL at `~/.synaps-cli/sessions/`.

Delete a single session:

```bash
rm ~/.synaps-cli/sessions/<session-id>.json
```

Purge all sessions:

```bash
rm -rf ~/.synaps-cli/sessions/
```

Sessions contain the full conversation including tool inputs and outputs. If you ran `cat /etc/passwd` during a session, that output is in the JSONL file.
