# Use Cases

Real-world workflows where SynapsCLI excels.

---

## Software Development

### Code Implementation
```
You: Add a rate limiter to the API server using a token bucket algorithm.
     It should support per-route configuration and return 429 with Retry-After header.
```
The agent reads your codebase, implements the feature, writes tests, and runs them — iterating until they pass.

### Debugging
```
You: The integration tests in tests/api_test.rs are failing with "connection refused".
     Find the root cause and fix it.
```
Load `systematic-debugging` skill for structured root-cause analysis. The agent reads logs, checks configs, forms hypotheses, and tests fixes.

### Code Review
Dispatch multiple specialist agents in parallel:
- Security reviewer → checks for vulnerabilities
- Performance reviewer → identifies bottlenecks
- Style reviewer → enforces conventions

Results synthesized into a unified review.

### Refactoring
```
You: Migrate all error handling from anyhow to thiserror with proper error types per module.
```
The agent scans the entire codebase, creates error enums, updates all call sites, and verifies with `cargo check`.

---

## System Administration

### Server Management
```
You: SSH into production, check disk usage, identify the largest log files,
     and rotate anything over 1GB.
```
Uses interactive shell sessions for persistent SSH connections.

### Infrastructure as Code
```
You: Write a Docker Compose file for our stack: Postgres, Redis, the API server,
     and an Nginx reverse proxy with SSL termination.
```

### Monitoring Setup
Combine with the event bus for autonomous monitoring:
```bash
# Alert triggers agent
synaps send '{"type":"user_message","content":"ALERT: API response time >2s. Investigate."}'
```

---

## Research & Analysis

### Codebase Understanding
```
You: I just cloned this repo. Give me a complete architecture overview —
     what are the main modules, how do they interact, what patterns are used?
```

### Technical Research
```
You: Research the current state of WebTransport vs WebSocket for real-time
     bidirectional communication. Compare latency, browser support, and complexity.
```

### Documentation Generation
```
You: Generate API documentation for every public function in src/lib.rs.
     Use rustdoc format with examples.
```

---

## DevOps & CI/CD

### Automated Agents (Watcher Mode)
Set up autonomous agents that trigger on events:

**File-Watch Agent:**
```toml
# ~/.synaps-cli/watcher/code-checker/config.toml
[agent]
trigger = "watch"
[watch]
paths = ["./src"]
patterns = ["*.rs"]
```
Agent runs `cargo check` and reports issues whenever source files change.

**Scheduled Agent:**
```bash
# Cron-triggered health check
0 */4 * * * synaps send '{"type":"user_message","content":"Run full test suite and report failures"}'
```

### CI Integration
```bash
# In your CI pipeline
echo "Explain these test failures and suggest fixes: $(cat test-output.log)" | synaps chat
```

---

## Multi-Agent Workflows

### Architecture Design
1. Dispatch `zero` (architect) for system design
2. Dispatch `spike` (executor) for implementation
3. Dispatch `shady` (critic) for review
4. Synthesize results

### Security Audit
1. Dispatch agents to scan different attack surfaces in parallel
2. Each reports findings with severity ratings
3. Parent agent consolidates into a priority-ordered report

### Large-Scale Refactoring
1. One agent per module/directory
2. Each refactors independently
3. Parent verifies no cross-module breakage

---

## Writing & Content

### Technical Writing
```
You: Write a blog post explaining our new rate limiter implementation.
     Target audience: mid-level developers. Include code snippets.
```

### Documentation Maintenance
```
You: The README is out of date. Read the current codebase and update it
     to reflect the actual features and usage patterns.
```

---

## Integration Patterns

### Slack/Discord Bot
Use `synaps rpc` mode — one process per conversation thread:
```bash
synaps rpc  # Receives JSON commands on stdin, emits events on stdout
```

### Web UI
Use `synaps server` — WebSocket API for custom frontends:
```javascript
const ws = new WebSocket('ws://localhost:PORT?token=TOKEN');
ws.send(JSON.stringify({type: 'prompt', id: '1', message: 'Hello'}));
```

### IDE Plugin
Use `synaps send` to push context from your editor into a running session:
```bash
synaps send "{\"type\":\"user_message\",\"content\":\"Review this file: $(cat current_file.rs)\"}"
```

---

## Who Uses SynapsCLI Best?

| User Type | Key Features |
|-----------|-------------|
| **Terminal-native developers** | TUI, system prompts, project-local plugins |
| **AI agent builders** | Extensions, watcher, RPC, multi-agent |
| **Cost-conscious teams** | Multi-provider, free tiers, prompt caching |
| **Security-conscious orgs** | Local-first, no telemetry, extension permissions |
| **DevOps engineers** | Event bus, cron integration, autonomous agents |
| **Researchers** | Session persistence, compaction, chain bookmarks |
