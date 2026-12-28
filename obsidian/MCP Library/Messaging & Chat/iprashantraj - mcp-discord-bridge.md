---
type: mcp
category: Messaging & Chat
name: iprashantraj/mcp-discord-bridge
repo: iprashantraj/mcp-discord-bridge
official: false
source: https://github.com/iprashantraj/mcp-discord-bridge
tags: [mcp, messaging-chat]
---

# iprashantraj/mcp-discord-bridge

> [!info] Small context
> Manage Discord channels, messages, forums, webhooks, members, roles, threads and moderation. Also runs as a standalone bot with slash commands.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [iprashantraj/mcp-discord-bridge](https://github.com/iprashantraj/mcp-discord-bridge)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Manage Discord channels, messages, forums, webhooks, members, roles, threads and moderation. Also runs as a standalone bot with slash commands.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "iprashantraj - mcp-discord-bridge": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
