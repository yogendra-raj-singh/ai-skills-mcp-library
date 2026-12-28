---
type: mcp
category: Messaging & Chat
name: sawa-zen/vrchat-mcp
repo: sawa-zen/vrchat-mcp
official: false
source: https://github.com/sawa-zen/vrchat-mcp
tags: [mcp, messaging-chat]
---

# sawa-zen/vrchat-mcp

> [!info] Small context
> Interact with the VRChat API: retrieve information about friends, worlds, avatars and more.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [sawa-zen/vrchat-mcp](https://github.com/sawa-zen/vrchat-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Interact with the VRChat API: retrieve information about friends, worlds, avatars and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sawa-zen - vrchat-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
