---
type: mcp
category: Messaging & Chat
name: kudosity/mcp
repo: kudosity/mcp
official: true
source: https://github.com/kudosity/mcp
tags: [mcp, messaging-chat]
---

# kudosity/mcp

> [!info] Small context
> Kudosity SMS, MMS and WhatsApp messaging: send messages, get delivery reports and replies, manage contacts and lists, configure webhooks and check balance.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [kudosity/mcp](https://github.com/kudosity/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Kudosity SMS, MMS and WhatsApp messaging: send messages, get delivery reports and replies, manage contacts and lists, configure webhooks and check balance.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kudosity - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
