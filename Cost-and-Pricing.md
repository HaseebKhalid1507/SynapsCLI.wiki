# Cost & Pricing

SynapsCLI is free. You pay for model provider API usage.

## Model Pricing (Anthropic, as of 2026)

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|---|---|---|
| Claude Fable | $10.00 | $50.00 |
| Claude Opus | $5.00 | $25.00 |
| Claude Sonnet | $3.00 | $15.00 |
| Claude Haiku | $1.00 | $5.00 |

Unknown models fall back to Sonnet pricing for cost display purposes.

### Cache Pricing

SynapsCLI's prompt caching saves significant cost:

- **Cache reads:** 10% of input price (90% discount on cached tokens)
- **Cache writes (5-minute TTL, default):** 125% of input price (one-time cost)
- **Cache writes (1-hour TTL, opt-in):** 200% of input price

The cache TTL is configurable via the `cache_ttl` config key (`5m` default /
`1h` / `hybrid`). If more than 5 minutes pass between turns, the default cache
expires and every turn pays full input price — sparse or long-running sessions
can opt into `1h` (cache survives gaps up to an hour) or `hybrid` (1h on the
rarely-rewritten tools/system prefix, cheap 5m writes on the per-turn message
tail). Anthropic models only. See the [Config Reference](Config-Reference).

With SynapsCLI's 90% cache hit rate, most of your context is served at the discounted cache-read rate.

---

## Free Providers

| Provider | Free Tier | Limitations |
|---|---|---|
| Groq | Free with API key | Rate limits (30 req/min) |
| Cerebras | Free with API key | Rate limits |
| NVIDIA NIM | Free with API key | Rate limits |
| SambaNova | Free with API key | Rate limits |
| HuggingFace | Free tier available | Varies by model |
| Local (Ollama) | Completely free | Your hardware |

---

## Cost Tracking

SynapsCLI displays session cost in the status bar, calculated per-turn:

```
Session: $0.0342 | Tokens: 12,450 in / 3,200 out
```

Use `synaps status` to check overall account usage and rate limit reset times.

---

## How SynapsCLI Saves You Money

### 1. Prompt Caching (90% hit rate)

Manual cache breakpoint placement achieves 90% cache hit rate vs ~53% with auto-cache. On a long session:

- First request: full price
- Subsequent requests: ~80% of context served at 10% cost

**Example — 100K token context session at Sonnet pricing:**

| Scenario | Cost per Request |
|---|---|
| Without caching | $0.30 |
| With 90% cache hits | $0.06 (80% savings) |

### 2. Model Switching

Use expensive models only when needed:

```
/model groq/llama-3.3-70b-versatile    # Free — use for simple tasks
/model claude-sonnet-4-6               # $3/$15 — balanced
/model claude-opus-4-7                 # $5/$25 — complex reasoning only
```

### 3. Compaction

`/compact` summarizes history into a short checkpoint, resetting context length. Shorter context = cheaper requests.

### 4. Thinking Control

| Level | Effect |
|---|---|
| `/thinking low` | Minimal reasoning — fewer output tokens |
| `/thinking adaptive` | Model decides — usually efficient |
| `/thinking xhigh` | Maximum reasoning — expensive, but worth it for hard problems |

---

## Estimating Costs

| Task | Model | Approx Cost |
|---|---|---|
| Quick question (1 turn) | Sonnet | $0.001–0.01 |
| Code review (5 turns) | Sonnet | $0.05–0.15 |
| Feature implementation (20 turns) | Sonnet | $0.20–0.80 |
| Complex architecture session (50+ turns) | Opus + xhigh | $2–10 |
| Same session with compaction | Opus | $0.50–3 |

---

## Budget Control (Watcher Mode)

For autonomous agents running under the watcher supervisor, set hard limits in the agent's `~/.synaps-cli/watcher/{name}/config.toml`:

```toml
[limits]
max_session_cost_usd = 1.0
max_daily_cost_usd = 10.0
```

The agent is forced to exit when either limit is hit. These are **watcher-agent config keys** — they do not belong in `~/.synaps-cli/config`. See [Watcher (Supervisor)](Watcher-(Supervisor)) for the full `config.toml` reference.

---

## Tips for Cost Efficiency

1. **Start with free providers** for experimentation and simple tasks.
2. **Escalate to paid models** only for complex reasoning or heavy tool use.
3. **Compact frequently** — don't let context bloat across long sessions.
4. **Use subagents with cheaper models** — dispatch grunt work to Sonnet while orchestrating with Opus.
5. **Watch the status bar** — it shows real-time cost accumulation.
6. **Set daily budgets** — especially important for autonomous watcher agents.
7. **Trust the cache** — don't restart sessions to "save tokens." You lose the cache and pay more.
