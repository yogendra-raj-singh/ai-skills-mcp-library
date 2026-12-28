---
type: mcp
category: Messaging & Chat
name: serenix-com/blueticks-mcp
repo: serenix-com/blueticks-mcp
official: false
source: https://github.com/serenix-com/blueticks-mcp
tags: [mcp, messaging-chat]
---

# serenix-com/blueticks-mcp

> [!info] Small context
> Read WhatsApp chats and messages, and send or schedule messages, from your own WhatsApp number through the Blueticks API.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [serenix-com/blueticks-mcp](https://github.com/serenix-com/blueticks-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Read WhatsApp chats and messages, and send or schedule messages, from your own WhatsApp number through the Blueticks API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "serenix-com - blueticks-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
