# Models and Providers

SynapsCLI supports **17+ providers** and **55+ models** through a unified provider engine. The agent loop is provider-blind — both Anthropic native and OpenAI-compatible paths produce identical tool-use, streaming, and context behavior.

---

## Contents

- [Native Anthropic Models](#native-anthropic-models)
- [OpenAI-Compatible Providers](#openai-compatible-providers)
- [Switching Models](#switching-models)
- [Provider Key Resolution](#provider-key-resolution)
- [Model Shorthand Syntax](#model-shorthand-syntax)
- [Testing Providers with /ping](#testing-providers-with-ping)
- [Favorite Models](#favorite-models)
- [Local Models (Ollama)](#local-models-ollama)

---

## Native Anthropic Models

Anthropic models are first-class citizens. No translation layer — the native API is used directly.

Set your key once:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

| Model ID | Alias | Characteristic |
|---|---|---|
| `claude-sonnet-4-6` | **default** | Balanced speed and capability |
| `claude-opus-4-7` | — | Most capable; best for complex tasks |
| `claude-opus-4-6` | — | Previous flagship |
| `claude-haiku-4-5-20251001` | — | Fastest; lowest cost |

The default model (`claude-sonnet-4-6`) is used when no `model` is set in config. Override it globally:

```toml
# ~/.config/synaps/config.toml
model = "claude-opus-4-7"
```

---

## OpenAI-Compatible Providers

All non-Anthropic providers go through a unified translation layer that normalizes requests and responses. From the agent's perspective, they are indistinguishable from the native path.

### Provider Registry

| Provider | Config Key | Env Var | Example Model |
|---|---|---|---|
| Groq | `groq` | `GROQ_API_KEY` | `groq/llama-3.3-70b-versatile` |
| Cerebras | `cerebras` | `CEREBRAS_API_KEY` | `cerebras/llama3.1-8b` |
| NVIDIA NIM | `nvidia` | `NVIDIA_API_KEY` | `nvidia/meta/llama-3.3-70b-instruct` |
| SambaNova | `sambanova` | `SAMBANOVA_API_KEY` | `sambanova/Meta-Llama-3.3-70B-Instruct` |
| OpenRouter | `openrouter` | `OPENROUTER_API_KEY` | `openrouter/meta-llama/llama-3.3-70b-instruct` |
| Google AI Studio | `google` | `GOOGLE_API_KEY` | `google/gemini-2.5-flash` |
| DeepInfra | `deepinfra` | `DEEPINFRA_API_KEY` | `deepinfra/meta-llama/Llama-3.3-70B-Instruct` |
| HuggingFace | `huggingface` | `HF_TOKEN` | `huggingface/meta-llama/Llama-3.3-70B-Instruct` |
| Fireworks AI | `fireworks` | `FIREWORKS_API_KEY` | `fireworks/accounts/fireworks/models/llama-v3p3-70b-instruct` |
| Hyperbolic | `hyperbolic` | `HYPERBOLIC_API_KEY` | `hyperbolic/meta-llama/Llama-3.3-70B-Instruct` |
| Scaleway | `scaleway` | `SCALEWAY_API_KEY` | `scaleway/llama-3.3-70b-instruct` |
| SiliconFlow | `siliconflow` | `SILICONFLOW_API_KEY` | `siliconflow/Qwen/Qwen3-8B` |
| Together AI | `together` | `TOGETHER_API_KEY` | `together/meta-llama/Llama-3.3-70B-Instruct-Turbo` |
| Chutes | `chutes` | `CHUTES_API_KEY` | See provider registry |
| Codestral (Mistral) | `codestral` | `CODESTRAL_API_KEY` | `codestral/codestral-latest` |
| Perplexity | `perplexity` | `PERPLEXITY_API_KEY`, `PPLX_API_KEY` | `perplexity/llama-3.1-sonar-large-128k-online` |
| OVHcloud | `ovhcloud` | `OVH_AI_ENDPOINTS_ACCESS_TOKEN` | `ovhcloud/Meta-Llama-3.3-70B-Instruct` |
| Local (Ollama, etc.) | `local` | — | `local/llama3` |

### Configuring Provider Keys

Export the relevant environment variable, or set keys directly in config to avoid re-exporting across sessions:

```toml
# ~/.config/synaps/config.toml

[provider.groq]
api_key = "gsk_..."

[provider.openrouter]
api_key = "sk-or-..."

[provider.google]
api_key = "AIza..."
```

Environment variables always work as a fallback (see [resolution order](#provider-key-resolution)).

---

## Switching Models

Three ways to change the active model, from most to least persistent:

### 1. Config file (permanent)

```toml
# ~/.config/synaps/config.toml
model = "groq/llama-3.3-70b-versatile"
```

### 2. Slash command (current session)

Switch mid-conversation without restarting:

```
/model groq/llama-3.3-70b-versatile
/model google/gemini-2.5-flash
/model claude-opus-4-7
```

The active model is shown in the status bar. Context from the current session is preserved.

### 3. Settings UI

```
/settings
```

Navigate to **Model picker** to browse all configured providers and their available models. Favorites (if set) appear pinned at the top.

---

## Provider Key Resolution

For each provider, SynapsCLI resolves credentials in this order:

```
config provider.{name}.api_key  →  environment variable  →  absent
```

1. **Config block** — `provider.groq.api_key` in `config.toml`
2. **Environment variable** — e.g. `GROQ_API_KEY`
3. **Absent** — API calls are not blocked at startup; they fail lazily with a descriptive error pointing to the missing key

This means you can mix approaches — commit provider blocks with keys omitted and supply secrets via environment at runtime.

---

## Model Shorthand Syntax

All non-Anthropic models use `provider/model-id` syntax. The **first slash** delimits the provider key from the model identifier. Any subsequent slashes are part of the model ID and are passed through unchanged.

```
groq/llama-3.3-70b-versatile
     └─ model ID (no nested slashes)

nvidia/meta/llama-3.3-70b-instruct
       └─────────────────────────── model ID (nested slashes preserved)

fireworks/accounts/fireworks/models/llama-v3p3-70b-instruct
          └──────────────────────────────────────────────── model ID
```

Anthropic model IDs have no provider prefix:

```
claude-opus-4-7          ✓  native Anthropic
anthropic/claude-opus-4-7  ✗  not valid
```

---

## Testing Providers with /ping

`/ping` contacts all providers for which a key is configured, in parallel, and reports latency and reachability.

```
/ping
```

Example output:

```
Provider        Status    Latency
──────────────  ────────  ───────
anthropic       ✓ ok      143 ms
groq            ✓ ok       61 ms
google          ✓ ok      208 ms
openrouter      ✓ ok      312 ms
cerebras        ✗ error   —        CEREBRAS_API_KEY not set
nvidia          ✓ ok      189 ms
```

Use `/ping` to confirm a new key is working before switching your active model.

---

## Favorite Models

Pin frequently used models to the top of the `/settings` model picker:

```toml
# ~/.config/synaps/config.toml
favorite_models = [
  "claude-opus-4-7",
  "groq/llama-3.3-70b-versatile",
  "google/gemini-2.5-flash",
]
```

Favorites appear in the order listed. All other available models follow in alphabetical order by provider.

---

## Local Models (Ollama)

Any OpenAI-compatible local server works via the `local` provider key.

### Setup with Ollama

**1. Start Ollama** (or any local server exposing an OpenAI-compatible endpoint):

```bash
ollama serve
```

**2. Pull a model:**

```bash
ollama pull llama3
ollama pull mistral
```

**3. Point SynapsCLI at the local server:**

```toml
# ~/.config/synaps/config.toml

[provider.local]
url = "http://localhost:11434/v1"
```

No `api_key` is required for Ollama. If your local server requires one, add `api_key = "..."` to the block.

**4. Switch to a local model:**

```
/model local/llama3
/model local/mistral
```

Or set it as your default:

```toml
model = "local/llama3"
```

### Using a Different Local Server

The `url` field accepts any base URL that serves OpenAI-compatible completions:

```toml
[provider.local]
url = "http://192.168.1.50:8080/v1"   # LM Studio on another machine
```

> **Note:** Tool use and structured output support depend on the local model and server. Not all local models support all agent features. If tool calls fail silently, check the server logs.
