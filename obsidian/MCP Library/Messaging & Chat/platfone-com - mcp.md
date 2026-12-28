---
type: mcp
category: Messaging & Chat
name: platfone-com/mcp
repo: platfone-com/mcp
official: false
source: https://github.com/platfone-com/mcp
tags: [mcp, messaging-chat]
---

# platfone-com/mcp

> [!info] Small context
> Rent virtual phone numbers worldwide, receive SMS and manage the full activation lifecycle via Platfone.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [platfone-com/mcp](https://github.com/platfone-com/mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Rent virtual phone numbers worldwide, receive SMS and manage the full activation lifecycle via Platfone.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "platfone-com - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
