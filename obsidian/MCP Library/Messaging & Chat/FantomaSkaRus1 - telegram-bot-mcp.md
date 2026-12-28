---
type: mcp
category: Messaging & Chat
name: FantomaSkaRus1/telegram-bot-mcp
repo: FantomaSkaRus1/telegram-bot-mcp
official: false
source: https://github.com/FantomaSkaRus1/telegram-bot-mcp
tags: [mcp, messaging-chat]
---

# FantomaSkaRus1/telegram-bot-mcp

> [!info] Small context
> Covers the entire Telegram Bot API.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [FantomaSkaRus1/telegram-bot-mcp](https://github.com/FantomaSkaRus1/telegram-bot-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Covers the entire Telegram Bot API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "fantomaskarus1 - telegram-bot-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
