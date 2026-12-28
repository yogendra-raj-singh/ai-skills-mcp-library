---
type: mcp
category: Messaging & Chat
name: PaSympa/discord-mcp
repo: PaSympa/discord-mcp
official: false
source: https://github.com/PaSympa/discord-mcp
tags: [mcp, messaging-chat]
---

# PaSympa/discord-mcp

> [!info] Small context
> Multi-guild Discord management: messages, channels, roles, forums, webhooks and moderation.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [PaSympa/discord-mcp](https://github.com/PaSympa/discord-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Multi-guild Discord management: messages, channels, roles, forums, webhooks and moderation.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pasympa - discord-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
