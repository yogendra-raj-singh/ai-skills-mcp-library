---
type: mcp
category: Messaging & Chat
name: GeiserX/telegram-archive-mcp
repo: GeiserX/telegram-archive-mcp
official: false
source: https://github.com/GeiserX/telegram-archive-mcp
tags: [mcp, messaging-chat]
---

# GeiserX/telegram-archive-mcp

> [!info] Small context
> Search and browse Telegram chat history stored in Telegram Archive: list chats, retrieve messages and run full-text search.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [GeiserX/telegram-archive-mcp](https://github.com/GeiserX/telegram-archive-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Search and browse Telegram chat history stored in Telegram Archive: list chats, retrieve messages and run full-text search.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "geiserx - telegram-archive-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
