---
type: mcp
category: Messaging & Chat
name: chatmaid/mcp
repo: chatmaid/mcp
official: true
source: https://github.com/chatmaid/mcp
tags: [mcp, messaging-chat]
---

# chatmaid/mcp

> [!info] Small context
> Chatmaid WhatsApp API: send messages to contacts and groups from a linked WhatsApp number, read replies, check delivery status and usage.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [chatmaid/mcp](https://github.com/chatmaid/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Chatmaid WhatsApp API: send messages to contacts and groups from a linked WhatsApp number, read replies, check delivery status and usage.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "chatmaid - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
