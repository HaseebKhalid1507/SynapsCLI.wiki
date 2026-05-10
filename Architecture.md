# Architecture

Technical overview for contributors and advanced users.

---

## System Diagram

```
┌─────────────────────────────────────────────────┐
│                   User Input                      │
├──────────┬──────────┬──────────┬────────────────┤
│   TUI    │   Chat   │  Agent   │    Server/RPC   │
│ (ratatui)│(headless)│(watcher) │  (WebSocket)    │
├──────────┴──────────┴──────────┴────────────────┤
│                   Engine                          │
│         (setup, commands, stream, session)        │
├─────────────────────────────────────────────────┤
│                   Runtime                         │
│    (orchestration loop, API calls, tool dispatch) │
├────────────────┬────────────────────────────────┤
│  Anthropic API │   OpenAI-Compatible Providers   │
│   (native SSE) │   (17 providers, translation)   │
├────────────────┴────────────────────────────────┤
│                 Tool Registry                     │
│  (bash, read, write, edit, grep, find, ls,       │
│   subagent, shell, mcp, load_skill)              │
├─────────────────────────────────────────────────┤
│               Extensions (Hook Bus)              │
│  (before/after_tool_call, before_message, etc.)  │
├─────────────────────────────────────────────────┤
│                    MCP Client                     │
│         (lazy-spawned, JSON-RPC over stdio)       │
└─────────────────────────────────────────────────┘
```

---

## Request Lifecycle

| Step | Location | What happens |
|------|----------|--------------|
| 1. User input | `tui/input.rs::process_submit()` | Builds a user message |
| 2. Stream kickoff | `runtime/mod.rs::Runtime::run_stream_with_messages()` | Starts the agent loop |
| 3. API body build | `runtime/api.rs::call_api_stream()` | Routes provider, sets cache breakpoints, configures thinking, serializes tool schemas |
| 4. SSE parse | Line-by-line reader | Emits `StreamEvent`s |
| 5. Tool dispatch | `runtime/stream.rs` | Collects tool-use blocks, executes in parallel via `tokio::spawn`, feeds results back |
| 6. Loop | Steps 3–5 | Repeats until `stop_reason != "tool_use"` |
| 7. UI update | Frontend (TUI / chat / agent / server) | Consumes `StreamEvent`s |

### Provider routing (step 3)

- Checks for a `provider/model` prefix on the model string.
- **OpenAI-compatible** → `openai/stream.rs` (translation layer).
- **Anthropic** → native path.

---

## Key Components

### Runtime — `src/runtime/`

The orchestration brain. Owns model config, thinking budget, system prompt, `ToolRegistry`, HTTP client, and turn limits.

| File | Responsibility |
|------|---------------|
| `mod.rs` | Orchestration loop |
| `api.rs` | Anthropic API construction + SSE parsing |
| `stream.rs` | Tool dispatch from streamed events |
| `openai/` | Provider engine (registry, translation, streaming) |

### Engine — `src/engine/`

Shared headless engine used by `chat` and `agent` modes.

| File | Responsibility |
|------|---------------|
| `setup.rs` | Boot sequence |
| `commands.rs` | Slash-command handling |
| `stream.rs` | `StreamEvent` consumer |
| `session.rs` | `ConversationState` |

### TUI — `src/tui/`

Interactive terminal UI built on [ratatui](https://github.com/ratatui-org/ratatui).

| File / Dir | Responsibility |
|------------|---------------|
| `app.rs` | Application state |
| `input.rs` | Key handling |
| `draw.rs` / `render.rs` | Rendering |
| `stream_handler.rs` | `StreamEvent` → UI mutation |
| `commands.rs` | Slash commands |
| `theme/` | 18 built-in palettes + user themes |
| `settings/` | Settings modal |

### Tools — `src/tools/`

10 built-in tools, each implementing the `Tool` trait:

```rust
#[async_trait]
pub trait Tool: Send + Sync {
    fn name(&self) -> &str;
    fn description(&self) -> &str;
    fn parameters(&self) -> serde_json::Value;  // JSON Schema
    async fn execute(&self, params: Value, ctx: ToolContext) -> Result<String>;
}
```

| Tool | Purpose |
|------|---------|
| `bash` | Execute shell commands |
| `read` | Read file contents |
| `write` | Create or overwrite files |
| `edit` | Surgical in-place edits |
| `grep` | Regex search over file contents |
| `find` | Glob-based file discovery |
| `ls` | Directory listing |
| `subagent` | Spawn an isolated child agent |
| `shell` | Persistent PTY session |
| `mcp` | Delegate to an MCP server tool |
| `load_skill` | Load a skill definition at runtime |

### Extensions — `src/extensions/`

Plugin system with a JSON-RPC runtime.

| File / Dir | Responsibility |
|------------|---------------|
| `hooks/` | `HookBus` dispatcher + event types |
| `permissions.rs` | Permission validation |
| `manifest.rs` | `plugin.json` parsing |
| `manager.rs` | Lifecycle management |
| `runtime/process.rs` | Process communication |

### Provider Engine — `src/runtime/openai/`

17 providers via a unified translation layer.

| File | Responsibility |
|------|---------------|
| `registry.rs` | Provider specs (API key env var, base URL, model list) |
| `translate.rs` | Anthropic ↔ OpenAI format conversion |
| `wire.rs` | SSE parser + tool-call accumulation |
| `stream.rs` | Streaming call path |

---

## `StreamEvent` — The Wire Format

Defined in `runtime/types.rs`. Every frontend (TUI, chat, agent, server) consumes the same events — the Runtime emits one shape regardless of upstream provider.

| Variant | Payload | Meaning |
|---------|---------|---------|
| `TextDelta` | `String` | Assistant text chunk |
| `ThinkingDelta` | `String` | Extended thinking content |
| `ToolUse` | `{ id, name, input }` | Tool invocation |
| `Usage` | `{ input_tokens, output_tokens }` | Token counts for the turn |
| `MessageStop` | — | Turn complete |
| `Error` | `String` | Stream-level error |

---

## Prompt Caching Strategy

Manual breakpoint placement — **not** Anthropic's auto-cache.

| Slot | Usage |
|------|-------|
| Markers 1–2 | Tools schema + system prompt |
| Markers 3–4 | Conversation history (advance every 4 user messages) |

**Rules:**
- Historical messages are **never modified** — prefix stability equals cache stability.
- Result: **~90% cache hit rate** vs ~53% with auto-cache.

---

## Concurrency Model

| Concern | Mechanism |
|---------|-----------|
| Async runtime | Tokio (full features) |
| Parallel tool execution | `tokio::spawn` per tool-use block |
| Subagents | Isolated task with own `Runtime` (`Clone` is cheap — Arc internals) |
| Watcher mode | Supervisor manages child processes |
| MCP servers | Lazy-spawned, async JSON-RPC over stdio |

---

## File Layout

```
src/
├── main.rs               # CLI entry, subcommand dispatch
├── lib.rs                # Crate root, re-exports
├── cmd/                  # Subcommand handlers
├── engine/               # Shared headless engine
├── core/                 # Config, models, sessions, auth, chains
├── runtime/              # Orchestration, API calls, streaming
│   └── openai/           # Provider engine (17 providers)
├── tools/                # 10 built-in tools
│   └── shell/            # PTY session management
├── tui/                  # Terminal UI
│   ├── theme/            # 18 palettes + user themes
│   └── settings/         # Settings modal
├── watcher/              # Supervisor daemon
├── mcp/                  # MCP client
├── extensions/           # Plugin system
├── skills/               # Skill discovery + commands
└── pricing.rs            # Unified cost tracking
```

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Single binary** | No daemon dependencies, no runtime installs |
| **Provider-blind agent loop** | Both API paths produce identical `StreamEvent` shapes |
| **Extensions fail open** | A crashed extension does not break the session |
| **Manual cache control** | Deterministic 90% hit rate; auto-cache is non-deterministic |
| **No subagent recursion** | Prevents infinite spawn loops |
| **Atomic file writes** | `write` tools use temp-file + rename to prevent corruption |
| **Clone-cheap `Runtime`** | Arc internals make subagent forking zero-cost |
