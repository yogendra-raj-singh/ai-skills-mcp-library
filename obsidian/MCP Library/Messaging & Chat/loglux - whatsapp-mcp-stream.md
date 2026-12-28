---
type: mcp
category: Messaging & Chat
name: loglux/whatsapp-mcp-stream
repo: loglux/whatsapp-mcp-stream
official: false
source: https://github.com/loglux/whatsapp-mcp-stream
tags: [mcp, messaging-chat]
---

# loglux/whatsapp-mcp-stream

> [!info] Small context
> WhatsApp integration with a web admin UI (QR login, status, settings), two-way media upload and download, and SQLite persistence.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [loglux/whatsapp-mcp-stream](https://github.com/loglux/whatsapp-mcp-stream)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
WhatsApp integration with a web admin UI (QR login, status, settings), two-way media upload and download, and SQLite persistence.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "loglux - whatsapp-mcp-stream": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
