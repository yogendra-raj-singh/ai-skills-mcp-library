---
type: mcp
category: Messaging & Chat
name: lharries/whatsapp-mcp
repo: lharries/whatsapp-mcp
official: false
source: https://github.com/lharries/whatsapp-mcp
tags: [mcp, messaging-chat]
---

# lharries/whatsapp-mcp

> [!info] Small context
> Search personal WhatsApp messages and contacts, and send messages to individuals or groups.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Search personal WhatsApp messages and contacts, and send messages to individuals or groups.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lharries - whatsapp-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
