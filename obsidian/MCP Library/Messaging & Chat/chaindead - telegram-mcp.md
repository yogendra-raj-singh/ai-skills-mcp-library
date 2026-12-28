---
type: mcp
category: Messaging & Chat
name: chaindead/telegram-mcp
repo: chaindead/telegram-mcp
official: false
source: https://github.com/chaindead/telegram-mcp
tags: [mcp, messaging-chat]
---

# chaindead/telegram-mcp

> [!info] Small context
> Telegram API integration: access user data, manage dialogs (chats, channels, groups), retrieve messages and handle read status.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [chaindead/telegram-mcp](https://github.com/chaindead/telegram-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Telegram API integration: access user data, manage dialogs (chats, channels, groups), retrieve messages and handle read status.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "chaindead - telegram-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
