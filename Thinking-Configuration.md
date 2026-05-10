# Thinking Configuration

Extended thinking lets Claude reason step-by-step in a private scratchpad before producing its final response. This improves quality on hard tasks — complex coding, debugging, analysis, math, and multi-step planning.

> **Claude-only feature.** Thinking is not available on non-Anthropic providers (Groq, OpenRouter, etc.).

---

## Thinking Levels

| Level | Budget Tokens | Best For |
|-------|--------------|----------|
| `low` | 1 – 2 048 | Simple questions, quick lookups |
| `medium` | 2 049 – 4 096 | Moderate complexity |
| `high` | 4 097 – 16 384 | Complex analysis, debugging |
| `xhigh` | 16 385+ | Maximum reasoning depth |
| `adaptive` | Model decides | Variable-complexity tasks; model self-allocates |

---

## Configuration

### Persist in config file

```toml
thinking = high
```

### Change for the current session

```
/thinking medium
```

### Via interactive settings

```
/settings → Thinking
```

---

## Two API Code Paths

SynapsCLI automatically selects the correct API shape based on the model. You never need to set this manually.

### Adaptive thinking — Opus 4.7+, Sonnet 4.7+, 5.x models

```json
{
  "thinking": { "type": "adaptive", "display": "summarized" },
  "output_config": { "effort": "high" }
}
```

- No `budget_tokens` field — the API rejects it on these models.
- The `effort` value (`low` / `medium` / `high`) maps from your configured level.

### Legacy thinking — Opus 4.6, Sonnet 4.6, Haiku, older models

```json
{
  "thinking": { "type": "enabled", "budget_tokens": 16384, "display": "summarized" }
}
```

- Uses a fixed token budget derived from your configured level.
- If you set `adaptive` on a legacy model, SynapsCLI falls back to `high` (16 384 tokens).

---

## Level → API Mapping

| Level | Adaptive effort | Legacy budget_tokens |
|-------|----------------|----------------------|
| `low` | `low` | 2 048 |
| `medium` | `medium` | 4 096 |
| `high` | `high` | 16 384 |
| `xhigh` | `high` | 16 384+ |
| `adaptive` | `high` *(model allocates)* | fallback → `high` |

---

## Context Window Interaction

Thinking content counts against the context window. For heavy thinking workloads, pair it with an expanded context:

```toml
thinking       = xhigh
context_window = 1m
```

The `1m` setting enables the 1 M-token context available on supported Claude models.

---

## Displayed Output

Thinking is shown as **summarized** — you see the key reasoning steps, not the full internal monologue. Look for the collapsible thinking block above Claude's final answer in the session output.

---

## Tips

| Scenario | Recommended level |
|----------|------------------|
| Quick Q&A, lookups | `low` |
| Code generation, refactoring | `high` |
| Difficult bugs, architecture decisions | `xhigh` |
| Mixed workload in a long session | `adaptive` |

- `xhigh` is the sweet spot for complex coding tasks where token budget is not a concern.
- `adaptive` works best when you're using a model 4.7+ and task complexity varies across a session.
- Lower levels save tokens and respond faster — don't default to `xhigh` for everything.
