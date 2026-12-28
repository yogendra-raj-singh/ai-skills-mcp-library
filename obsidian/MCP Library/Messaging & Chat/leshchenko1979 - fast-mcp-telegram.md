---
type: mcp
category: Messaging & Chat
name: leshchenko1979/fast-mcp-telegram
repo: leshchenko1979/fast-mcp-telegram
official: false
source: https://github.com/leshchenko1979/fast-mcp-telegram
tags: [mcp, messaging-chat]
---

# leshchenko1979/fast-mcp-telegram

> [!info] Small context
> Telegram access with direct API calls, multi-user auth, an HTTP-MTProto bridge, file attachments and voice transcription.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [leshchenko1979/fast-mcp-telegram](https://github.com/leshchenko1979/fast-mcp-telegram)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Telegram access with direct API calls, multi-user auth, an HTTP-MTProto bridge, file attachments and voice transcription.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "leshchenko1979 - fast-mcp-telegram": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
