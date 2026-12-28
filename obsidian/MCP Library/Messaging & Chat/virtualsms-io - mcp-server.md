---
type: mcp
category: Messaging & Chat
name: virtualsms-io/mcp-server
repo: virtualsms-io/mcp-server
official: false
source: https://github.com/virtualsms-io/mcp-server
tags: [mcp, messaging-chat]
---

# virtualsms-io/mcp-server

> [!info] Small context
> Receive SMS verification codes on virtual phone numbers for services like WhatsApp, Telegram and Google: find and buy numbers and extract codes.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [virtualsms-io/mcp-server](https://github.com/virtualsms-io/mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Receive SMS verification codes on virtual phone numbers for services like WhatsApp, Telegram and Google: find and buy numbers and extract codes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "virtualsms-io - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
