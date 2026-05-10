# Sessions and Continuations

SynapsCLI persists every session to disk automatically — for resumption, review, and long-running projects that span multiple compaction cycles.

---

## How Sessions Work

| Property | Detail |
|---|---|
| Identity | Each session gets a unique timestamp-based ID (`YYYYMMDD-HHMMSS-XXXX`) |
| Storage | `~/.synaps-cli/sessions/{id}.json` |
| Format | JSON — a single JSON object representing the full session |
| Saving | Continuous auto-save; no manual step required |

Sessions survive crashes. Work is preserved up to the last fully written message even if you force-quit.

---

## Resuming a Session

```bash
synaps --continue                   # Resume the most recent session
synaps --continue 20240115          # Resume by partial session ID (substring match)
synaps --continue my-project        # Resume by name (/saveas alias or chain bookmark)
```

### Resolution Order

When you pass a name or partial ID, `--continue` resolves it in this order:

1. **Chain bookmark** — named pointer in `~/.synaps-cli/chains/{name}.json`
2. **Session alias** — name assigned via `/saveas`
3. **Partial session ID** — substring/contains match against stored IDs

The first match wins.

---

## Naming a Session

Assign a human-readable name from inside any session:

```
/saveas my-project
```

Names must be lowercase and contain only `[a-z0-9-]` characters, with a maximum of 40 characters. Uppercase letters and underscores are not allowed.

After this, `synaps --continue my-project` resumes the session by name.

---

## Session Chains

A chain is a named bookmark that **automatically advances** when you compact. Use chains for projects that will outlive a single context window.

```
/chain my-project
```

Creates `~/.synaps-cli/chains/my-project.json` pointing to the current session. When you run `/compact`, the chain pointer updates to the new session automatically. Chain names follow the same rules as `/saveas` names: lowercase `[a-z0-9-]` only, max 40 chars.

```
Session A  →  /compact  →  Session B  →  /compact  →  Session C
   ↑                           ↑                           ↑
my-project               my-project                  my-project
(auto-advances each time)
```

`synaps --continue my-project` always lands you at the latest session in the chain.

---

## Compaction

When context grows large, compact to summarize and continue in a fresh session:

```
/compact
```

**What happens:**

1. The current conversation is summarized using `compaction_model`
2. A new session is created with exactly 2 synthetic messages: the summary as a user turn, followed by a fixed assistant acknowledgment
3. Any chain bookmark pointing to the old session advances to the new one

### Compaction Config

```toml
compaction = true                      # Enable / disable compaction
compaction_model = claude-sonnet-4-6   # Model used to write the summary
compaction_thinking = medium           # Thinking level for summarization
compaction_threshold = 5000            # Token count that triggers auto-compact
```

> Auto-compact fires when `compaction = true` and the session exceeds `compaction_threshold` tokens.

---

## Listing Sessions

```
/sessions
```

Displays recent sessions with timestamps and message counts.

---

## Storage Layout

```
~/.synaps-cli/
├── sessions/
│   ├── 20240115-143022-a3f8.json
│   ├── 20240116-091545-b7c2.json
│   └── ...
└── chains/
    ├── my-project.json
    └── ...
```

Each `.json` file is a single JSON object representing the full session, including all messages with roles `user`, `assistant`, `tool_use`, or `tool_result`.

---

## Quick Reference

| Goal | Command |
|---|---|
| Resume latest session | `synaps --continue` |
| Resume by ID substring | `synaps --continue 20240115` |
| Resume by name | `synaps --continue my-project` |
| Name the current session | `/saveas my-project` |
| Create / attach a chain | `/chain my-project` |
| Compact context | `/compact` |
| List recent sessions | `/sessions` |
