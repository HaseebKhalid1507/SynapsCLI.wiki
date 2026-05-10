# Sessions and Continuations

SynapsCLI persists every session to disk automatically — for resumption, review, and long-running projects that span multiple compaction cycles.

---

## How Sessions Work

| Property | Detail |
|---|---|
| Identity | Each session gets a unique UUID |
| Storage | `~/.synaps-cli/sessions/{uuid}.jsonl` |
| Format | JSONL — one JSON message object per line |
| Saving | Continuous auto-save; no manual step required |

Sessions survive crashes. Work is preserved up to the last fully written message even if you force-quit.

---

## Resuming a Session

```bash
synaps --continue                   # Resume the most recent session
synaps --continue abc123            # Resume by partial session ID (prefix match)
synaps --continue my-project        # Resume by name (/saveas alias or chain bookmark)
```

### Resolution Order

When you pass a name or partial ID, `--continue` resolves it in this order:

1. **Chain bookmark** — named pointer in `~/.synaps-cli/chains/{name}.json`
2. **Session alias** — name assigned via `/saveas`
3. **Partial session ID** — prefix match against stored UUIDs

The first match wins.

---

## Naming a Session

Assign a human-readable name from inside any session:

```
/saveas my-project
```

After this, `synaps --continue my-project` resumes the session by name.

---

## Session Chains

A chain is a named bookmark that **automatically advances** when you compact. Use chains for projects that will outlive a single context window.

```
/chain my-project
```

Creates `~/.synaps-cli/chains/my-project.json` pointing to the current session. When you run `/compact`, the chain pointer updates to the new session automatically.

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
2. A new session is created with the summary as its initial context
3. The most recent messages are carried forward (see `compaction_keep_recent`)
4. Any chain bookmark pointing to the old session advances to the new one

### Compaction Config

```toml
compaction = true                      # Enable / disable compaction
compaction_model = claude-sonnet-4-6   # Model used to write the summary
compaction_thinking = medium           # Thinking level for summarization
compaction_threshold = 5000            # Token count that triggers auto-compact
compaction_keep_recent = 4             # Number of recent messages preserved post-compact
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
│   ├── 550e8400-e29b-41d4-a716-446655440000.jsonl
│   ├── 6ba7b810-9dad-11d1-80b4-00c04fd430c8.jsonl
│   └── ...
└── chains/
    ├── my-project.json
    └── ...
```

Each line in a `.jsonl` file is a JSON object representing one message — role `user`, `assistant`, `tool_use`, or `tool_result`.

---

## Quick Reference

| Goal | Command |
|---|---|
| Resume latest session | `synaps --continue` |
| Resume by UUID prefix | `synaps --continue abc123` |
| Resume by name | `synaps --continue my-project` |
| Name the current session | `/saveas my-project` |
| Create / attach a chain | `/chain my-project` |
| Compact context | `/compact` |
| List recent sessions | `/sessions` |
