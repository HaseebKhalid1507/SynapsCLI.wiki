# MCP Integration

SynapsCLI includes a built-in MCP (Model Context Protocol) client compatible with the same `mcp.json` format used by Claude Code and Gemini CLI.

## What is MCP?

MCP is an open protocol for connecting AI agents to external tool servers. Any MCP-compliant server can expose tools that SynapsCLI's agent can call — databases, APIs, file systems, custom business logic.

## Configuration

Create `~/.synaps-cli/mcp.json` (or `~/.synaps-cli/{profile}/mcp.json` for profiles):

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/allowed-dir"],
      "env": {}
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"],
      "env": {}
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_..."
      }
    }
  }
}
```

This format is **identical** to Claude Code's MCP configuration — servers configured for Claude Code work with SynapsCLI without changes.

## How It Works

1. SynapsCLI reads `mcp.json` on startup
2. Servers are **lazy-spawned** — no startup cost until first use
3. The AI calls `connect_mcp_server(server: "filesystem")` to activate a server
4. The server's tools are dynamically registered and immediately available
5. Tool names are prefixed: `ext__filesystem__read_file` (avoids collisions with built-in tools)
6. Communication uses JSON-RPC 2.0 over stdio (same transport as LSP)

## Connecting in a Session

The AI uses the `connect_mcp_server` tool:

```
connect_mcp_server(server: "filesystem")
```

Once connected, all tools from that server are available for the rest of the session. Reconnecting to an already-active server is a no-op.

### Tool Name Prefixing

Registered MCP tools are namespaced to prevent collisions:

| MCP server | MCP tool name | Registered as |
|------------|---------------|---------------|
| `filesystem` | `read_file` | `ext__filesystem__read_file` |
| `postgres` | `query` | `ext__postgres__query` |
| `github` | `create_issue` | `ext__github__create_issue` |

The agent resolves these transparently — you do not need to use the prefixed names in prompts.

## Available MCP Servers

Popular servers that work with SynapsCLI out of the box:

| Server | Package | What it does |
|--------|---------|--------------|
| Filesystem | `@modelcontextprotocol/server-filesystem` | Read/write files in allowed directories |
| PostgreSQL | `@modelcontextprotocol/server-postgres` | Query databases |
| GitHub | `@modelcontextprotocol/server-github` | Repos, issues, PRs |
| Brave Search | `@modelcontextprotocol/server-brave-search` | Web search |
| Google Drive | `@modelcontextprotocol/server-gdrive` | Access Drive files |
| Slack | `@modelcontextprotocol/server-slack` | Read/send Slack messages |
| Memory | `@modelcontextprotocol/server-memory` | Key-value persistent memory |
| Custom | Any binary | Build your own with the MCP SDK |

## Custom MCP Servers

Any binary that speaks MCP's JSON-RPC protocol over stdio works:

```json
{
  "mcpServers": {
    "my-tool": {
      "command": "/path/to/my-binary",
      "args": ["--mode", "mcp"],
      "env": {
        "API_KEY": "secret"
      }
    }
  }
}
```

Test a server manually before configuring it:

```bash
echo '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{}}' | /path/to/my-binary
```

A conformant server will return a JSON-RPC result object with `serverInfo` and `capabilities`.

## Constraints

| Constraint | Detail |
|------------|--------|
| Subagent access | `connect_mcp_server` is **not** available to subagents — parent session only |
| Session scope | Servers persist for the session duration; no cross-session sharing |
| First-connect cost | Spawn overhead is paid once; subsequent calls are instant |
| Crash recovery | If a server process dies, its tools become unavailable — no auto-restart |
| Tool namespace | All tools prefixed with `ext__{server}__` to avoid collisions |

## Migration from Claude Code

If you already have MCP configured for Claude Code, copy or symlink the config file directly — the format is identical.

**Copy:**
```bash
cp ~/.claude/mcp.json ~/.synaps-cli/mcp.json
```

**Symlink (share the same config across both tools):**
```bash
ln -s ~/.claude/mcp.json ~/.synaps-cli/mcp.json
```

## Profile-Scoped MCP Config

When using a named profile, place `mcp.json` alongside the profile config:

```
~/.synaps-cli/
├── mcp.json              # default profile
├── config                # default profile config
├── work/
│   ├── mcp.json          # work profile — different servers/credentials
│   └── config
└── personal/
    ├── mcp.json
    └── config
```

Set `SYNAPS_PROFILE=work` to activate the work profile and its corresponding `mcp.json`. See [[Configuration]] for details on the profile system.

## Tips

- Use MCP for anything the built-in tools don't cover: databases, external APIs, specialized access
- Lazy loading means unused servers add zero startup cost
- Pass API keys in `env` — they're scoped to the server process and not logged
- Use the Memory server to persist facts across sessions without storing them in context
- For multiple environments (dev/prod databases), use profiles with separate `mcp.json` files
