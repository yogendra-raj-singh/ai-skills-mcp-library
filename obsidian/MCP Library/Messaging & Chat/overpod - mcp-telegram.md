---
type: mcp
category: Messaging & Chat
name: overpod/mcp-telegram
repo: overpod/mcp-telegram
official: false
source: https://github.com/overpod/mcp-telegram
tags: [mcp, messaging-chat]
---

# overpod/mcp-telegram

> [!info] Small context
> Telegram via MTProto: read chats, search messages, download media and manage contacts, with QR code login.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [overpod/mcp-telegram](https://github.com/overpod/mcp-telegram)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Telegram via MTProto: read chats, search messages, download media and manage contacts, with QR code login.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "overpod - mcp-telegram": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
