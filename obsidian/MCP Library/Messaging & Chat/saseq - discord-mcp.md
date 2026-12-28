---
type: mcp
category: Messaging & Chat
name: saseq/discord-mcp
repo: SaseQ/discord-mcp
official: false
source: https://github.com/SaseQ/discord-mcp
tags: [mcp, messaging-chat]
---

# saseq/discord-mcp

> [!info] Small context
> Interact with Discord and automate tasks.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [saseq/discord-mcp](https://github.com/SaseQ/discord-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Interact with Discord and automate tasks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "saseq - discord-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
