# SynapsCLI

> **Terminal Native Agent Harness**

SynapsCLI is a terminal-native AI agent runtime written in Rust. It gives you a single, portable binary that connects to 17 providers and 55+ models, manages persistent sessions, orchestrates multi-agent pipelines, and runs a local WebSocket server — all from your terminal with no cloud dependency, no Electron, and no runtime to install.

Whether you're running a one-shot prompt, supervising a fleet of autonomous subagents, or embedding AI into your own tooling via the RPC protocol, SynapsCLI is the harness that stays out of your way and lets the model work.

---

## Highlights

| Feature | Detail |
|---|---|
| **Single binary** | One `synaps` executable — copy it anywhere and run |
| **Providers** | 17 supported providers (OpenAI, Anthropic, Gemini, Ollama, and more) |
| **Models** | 55+ models available out of the box |
| **Plugins & Extensions** | Load plugins that provide skills, commands, keybinds, and hook processes (extensions) from local directories |
| **Multi-agent** | Named agents, spawnable subagents, and a supervisor watcher mode |
| **Sessions** | Persistent, resumable conversation sessions with full history |
| **Themes** | Built-in terminal themes with full color and layout control |
| **WebSocket server** | Built-in local server for external tool and IDE integration |

---

## Table of Contents

### Getting Started
- [[Installation]]
- [[Configuration]]
- [[Your First Session]]

### Core Concepts
- [[Modes and Subcommands]]
- [[Tools]]
- [[Sessions and Continuations]]
- [[Models and Providers]]
- [[Thinking Configuration]]
- [[Themes]]

### Multi-Agent
- [[Named Agents]]
- [[Subagents]]
- [[Watcher (Supervisor)]]

### Plugins & Extensions
- [[Plugins]]
- [[Extensions Overview]]
- [[Writing an Extension]]
- [[Extension Hooks and Permissions]]

### Server & Integration
- [[WebSocket Server]]
- [[RPC Protocol]]
- [[Event Bus]]
- [[MCP Integration]]

### Reference
- [[CLI Reference]]
- [[Config Reference]]
- [[Slash Commands]]
- [[Keyboard Shortcuts]]

### Guides
- [[Skills]]
- [[Tips and Tricks]]
- [[Use Cases]]
- [[Cost and Pricing]]
- [[FAQ and Troubleshooting]]
- [[Privacy and Security]]

### For Agents (AI-Readable)
- [[Agent Guide]]
- [[Agent Tool Reference]]
- [[Agent Patterns]]

### Development
- [[Architecture]]
- [[Contributing]]

---

## Quick Links

| I want to… | Go to |
|---|---|
| Install SynapsCLI | [[Installation]] |
| Set up my API keys | [[Configuration]] |
| Run my first prompt | [[Your First Session]] |
| Switch models or providers | [[Models and Providers]] |
| Resume a past conversation | [[Sessions and Continuations]] |
| Add plugins or custom hooks | [[Extensions Overview]] |
| Spawn and coordinate agents | [[Subagents]] |
| Integrate via WebSocket | [[WebSocket Server]] |
| Understand costs | [[Cost and Pricing]] |
| Troubleshoot issues | [[FAQ and Troubleshooting]] |
| Optimize my workflow | [[Tips and Tricks]] |
| See every CLI flag | [[CLI Reference]] |
| Onboard an AI agent | [[Agent Guide]] |
| Contribute or build locally | [[Contributing]] |
