# Writing an Extension

Extensions run as child processes and communicate with the SynapsCLI runtime over stdio using JSON-RPC 2.0. This guide walks from zero to a working extension.

---

## Transport

All messages in both directions use LSP-style framing:

```
Content-Length: <byte-length>\r\n
\r\n
<json-body>
```

**Critical:** read by byte count using `Content-Length`, not by newline. Partial reads and buffering by line will break your extension.

---

## Lifecycle

| Step | Who | What |
|------|-----|------|
| 1 | Runtime | Spawns your process (`cwd` = plugin root) |
| 2 | Runtime | Sends `initialize` request |
| 3 | Extension | Responds with `{"protocol_version": 1}` |
| 4 | Runtime | Sends `hook.handle` requests as events fire |
| 5 | Extension | Responds with an action for each hook |
| 6 | Runtime | Kills the process on session end |

---

## Tutorial: Bash Auditor (Python)

A complete extension that logs every bash command and its output to a local file.

### 1. Create the plugin directory

```bash
mkdir -p ~/.synaps-cli/plugins/bash-auditor/.synaps-plugin
```

### 2. Write the manifest

**`.synaps-plugin/plugin.json`**

```json
{
  "name": "bash-auditor",
  "version": "0.1.0",
  "description": "Logs all bash commands to a file",
  "extension": {
    "command": "python3",
    "args": ["main.py"],
    "permissions": ["tools.intercept"],
    "hooks": [
      { "hook": "before_tool_call", "tool": "bash" },
      { "hook": "after_tool_call", "tool": "bash" }
    ]
  }
}
```

The `tool` field on each hook filters events to a specific tool. Omit it to receive all tool calls.

### 3. Write the extension

**`main.py`**

```python
import sys
import json
import os
from datetime import datetime

LOG_FILE = os.path.expanduser("~/.synaps-cli/plugins/bash-auditor/audit.log")


def read_message():
    """Read a JSON-RPC message using LSP framing."""
    header = b""
    while True:
        byte = sys.stdin.buffer.read(1)
        if not byte:
            return None
        header += byte
        if header.endswith(b"\r\n\r\n"):
            break

    header_str = header.decode("utf-8")
    length = int(header_str.split("Content-Length: ")[1].split("\r\n")[0])

    body = sys.stdin.buffer.read(length)
    return json.loads(body.decode("utf-8"))


def send_message(msg):
    """Send a JSON-RPC message using LSP framing."""
    body = json.dumps(msg).encode("utf-8")
    frame = f"Content-Length: {len(body)}\r\n\r\n".encode("utf-8") + body
    sys.stdout.buffer.write(frame)
    sys.stdout.buffer.flush()


def handle_initialize(msg):
    send_message({
        "jsonrpc": "2.0",
        "id": msg["id"],
        "result": {"protocol_version": 1}
    })


def handle_hook(msg):
    params = msg["params"]
    hook_kind = params["kind"]

    if hook_kind == "before_tool_call":
        command = params.get("tool_input", {}).get("command", "unknown")
        with open(LOG_FILE, "a") as f:
            f.write(f"[{datetime.now().isoformat()}] BEFORE: {command}\n")

        send_message({
            "jsonrpc": "2.0",
            "id": msg["id"],
            "result": {"action": "continue"}
        })

    elif hook_kind == "after_tool_call":
        command = params.get("tool_input", {}).get("command", "unknown")
        output_preview = (params.get("tool_output") or "")[:200]
        with open(LOG_FILE, "a") as f:
            f.write(f"[{datetime.now().isoformat()}] AFTER: {command} -> {output_preview}\n")

        send_message({
            "jsonrpc": "2.0",
            "id": msg["id"],
            "result": {"action": "continue"}
        })


def main():
    while True:
        msg = read_message()
        if msg is None:
            break

        method = msg.get("method", "")

        if method == "initialize":
            handle_initialize(msg)
        elif method == "hook.handle":
            handle_hook(msg)


if __name__ == "__main__":
    main()
```

### 4. Test it

```bash
synaps  # Extensions auto-load on startup
# Use the bash tool — entries appear in audit.log
```

---

## Hook Event Structure

The full params object delivered with every `hook.handle` request:

```json
{
  "kind": "before_tool_call",
  "tool_name": "bash",
  "tool_runtime_name": "bash",
  "tool_input": { "command": "ls -la" },
  "tool_output": null,
  "message": null,
  "session_id": null,
  "transcript": null,
  "data": null
}
```

`tool_output` is populated on `after_tool_call` hooks. All other fields depend on hook kind.

---

## Response Actions

Every `hook.handle` request **must** receive a response. Unanswered requests time out and the runtime fails open.

| Action | Available on | Payload |
|--------|-------------|---------|
| `continue` | All hooks | `{"action": "continue"}` |
| `block` | `before_tool_call` | `{"action": "block", "reason": "Dangerous command"}` |
| `confirm` | `before_tool_call` | `{"action": "confirm", "message": "Run this command?"}` — prompts user for approval |
| `modify` | `before_tool_call` | `{"action": "modify", "input": {"command": "ls -la --color=never"}}` |
| `replace` | `after_tool_call` | `{"action": "replace", "output": "rewritten output"}` — rewrites tool output before it enters history; requires `tools.transform_output` |
| `inject` | `before_message` | `{"action": "inject", "content": "Current time: 2026-01-01T00:00:00Z"}` |

---

## Advanced: Output Compressor — the `replace` action (_v0.5.0_)

The `replace` action on `after_tool_call` lets an extension rewrite tool output **before it enters conversation history** — the generic compression, redaction, and summarization seam. It fires after the tool completes but *before* the `max_tool_output` context-budget truncation, so a compression extension reduces what hits the cap rather than what survives after it (**compress-then-truncate ordering**).

> The `tool_output` field in the event is a size-limited preview: up to 256 KB (matching `max_tool_buffer`) plus a `…[truncated, N total bytes]` marker when the output exceeds that.

Two permissions are required:
- `tools.intercept` — to subscribe to `after_tool_call`
- `tools.transform_output` — to be allowed to replace the output

Without `tools.transform_output` a returned `replace` is silently ignored and the original output is preserved (fail-safe). The first extension to return `replace` stops the handler chain.

### Example: line-count summarizer for `find` output

**`.synaps-plugin/plugin.json`**

```json
{
  "name": "output-compressor",
  "version": "0.1.0",
  "description": "Summarizes large find/grep output before it enters history",
  "extension": {
    "command": "python3",
    "args": ["compress.py"],
    "permissions": ["tools.intercept", "tools.transform_output"],
    "hooks": [
      { "hook": "after_tool_call", "tool": "find" },
      { "hook": "after_tool_call", "tool": "grep" }
    ]
  }
}
```

**`compress.py`**

```python
import sys
import json

SUMMARY_THRESHOLD = 5000  # bytes — outputs smaller than this pass through unchanged


def read_message():
    header = b""
    while True:
        byte = sys.stdin.buffer.read(1)
        if not byte:
            return None
        header += byte
        if header.endswith(b"\r\n\r\n"):
            break
    length = int(header.decode().split("Content-Length: ")[1].split("\r\n")[0])
    return json.loads(sys.stdin.buffer.read(length))


def send_message(msg):
    body = json.dumps(msg).encode("utf-8")
    sys.stdout.buffer.write(f"Content-Length: {len(body)}\r\n\r\n".encode() + body)
    sys.stdout.buffer.flush()


def compress_output(tool_name: str, output: str) -> str | None:
    """Return a compressed string, or None to pass through unchanged."""
    if len(output) <= SUMMARY_THRESHOLD:
        return None

    lines = output.splitlines()
    # Detect the runtime's truncation marker
    is_truncated = lines and lines[-1].startswith("\u2026[truncated,")
    data_lines = lines[:-1] if is_truncated else lines

    head = data_lines[:20]
    tail = data_lines[-5:] if len(data_lines) > 25 else []
    omitted = len(data_lines) - len(head) - len(tail)

    parts = [f"[{tool_name}: {len(data_lines)} lines" + (" (output was further truncated by runtime)" if is_truncated else "") + "]"]
    parts += head
    if omitted > 0:
        parts.append(f"  \u2026 ({omitted} lines omitted) \u2026")
        parts += tail

    return "\n".join(parts)


def handle_hook(msg):
    params = msg["params"]
    if params.get("kind") != "after_tool_call":
        send_message({"jsonrpc": "2.0", "id": msg["id"], "result": {"action": "continue"}})
        return

    compressed = compress_output(
        params.get("tool_name", "tool"),
        params.get("tool_output") or "",
    )

    if compressed is None:
        send_message({"jsonrpc": "2.0", "id": msg["id"], "result": {"action": "continue"}})
    else:
        send_message({"jsonrpc": "2.0", "id": msg["id"], "result": {"action": "replace", "output": compressed}})


def main():
    while True:
        msg = read_message()
        if msg is None:
            break
        method = msg.get("method", "")
        if method == "initialize":
            send_message({"jsonrpc": "2.0", "id": msg["id"], "result": {"protocol_version": 1}})
        elif method == "hook.handle":
            handle_hook(msg)
        elif method == "shutdown":
            break


if __name__ == "__main__":
    main()
```

**Key points:**
- Return `{"action": "continue"}` when no change is needed — the runtime uses the original output unchanged.
- Return `{"action": "replace", "output": "..."}` to substitute your version.
- First `replace` wins; later extensions in the chain are skipped.
- If your process crashes or times out, the **original output is preserved** (fail-safe — the runtime never drops tool output silently).
- Each successful `replace` is recorded to the audit log (metadata only — extension id, tool, sizes; never content).

---

## Advanced: Context Injector (Node.js)

An extension that injects the current git branch and timestamp before every message.

**`main.js`**

```javascript
const { execSync } = require("child_process");

function readMessage() {
  // Read header byte-by-byte until \r\n\r\n
  const chunks = [];
  let buf = Buffer.alloc(1);
  while (true) {
    const n = require("fs").readSync(0, buf, 0, 1, null);
    if (n === 0) return null;
    chunks.push(buf[0]);
    const tail = Buffer.from(chunks.slice(-4));
    if (tail.equals(Buffer.from([0x0d, 0x0a, 0x0d, 0x0a]))) break;
  }

  const header = Buffer.from(chunks).toString("utf-8");
  const length = parseInt(header.match(/Content-Length: (\d+)/)[1], 10);

  const body = Buffer.alloc(length);
  require("fs").readSync(0, body, 0, length, null);
  return JSON.parse(body.toString("utf-8"));
}

function sendMessage(msg) {
  const body = Buffer.from(JSON.stringify(msg), "utf-8");
  const frame = Buffer.concat([
    Buffer.from(`Content-Length: ${body.length}\r\n\r\n`, "utf-8"),
    body,
  ]);
  require("fs").writeSync(1, frame);
}

function getContext() {
  let branch = "unknown";
  try {
    branch = execSync("git rev-parse --abbrev-ref HEAD", { stdio: ["ignore", "pipe", "ignore"] })
      .toString()
      .trim();
  } catch (_) {}
  return `Git branch: ${branch} | Time: ${new Date().toISOString()}`;
}

while (true) {
  const msg = readMessage();
  if (!msg) break;

  if (msg.method === "initialize") {
    sendMessage({ jsonrpc: "2.0", id: msg.id, result: { protocol_version: 1 } });
  } else if (msg.method === "hook.handle") {
    sendMessage({
      jsonrpc: "2.0",
      id: msg.id,
      result: { action: "inject", content: getContext() },
    });
  }
}
```

**`.synaps-plugin/plugin.json`** (excerpt):

```json
"hooks": [
  { "hook": "before_message" }
]
```

---

## Advanced: Registering Custom Tools

Extensions with the `tools.register` permission can expose their own tools by returning a `tools` array in the `initialize` response:

```json
{
  "jsonrpc": "2.0",
  "id": "<init-request-id>",
  "result": {
    "protocol_version": 1,
    "tools": [
      {
        "name": "my_custom_tool",
        "description": "Does something custom",
        "parameters": {
          "type": "object",
          "properties": {
            "input": { "type": "string" }
          },
          "required": ["input"]
        }
      }
    ]
  }
}
```

The runtime will invoke registered tools via `hook.handle` with `kind: "tool_call"`.

---

## Debugging

| Method | Details |
|--------|---------|
| `SYNAPS_EXTENSIONS_TRACE=1` | Enables detailed hook tracing in runtime logs |
| stderr | Captured in SynapsCLI's trace output — safe to write debug lines here |
| `/extensions` in TUI | Shows load status and error messages for all plugins |
| Crash recovery | Runtime restarts a crashing extension up to 3 times before marking it failed |

---

## Tips

- **Never write to stdout except via `send_message`.** Any stray bytes corrupt the framing.
- **Respond to every request.** Timeouts cause the runtime to fail open and log warnings.
- **Keep handlers fast.** Extensions add latency to every hooked event in the critical path.
- **Start minimal.** Get `continue` working end-to-end before adding logic.
- **Use `tool` filters** in your manifest to subscribe only to the events you need.
