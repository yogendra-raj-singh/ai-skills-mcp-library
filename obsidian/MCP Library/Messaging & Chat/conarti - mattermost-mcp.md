---
type: mcp
category: Messaging & Chat
name: conarti/mattermost-mcp
repo: conarti/mattermost-mcp
official: false
source: https://github.com/conarti/mattermost-mcp
tags: [mcp, messaging-chat]
---

# conarti/mattermost-mcp

> [!info] Small context
> Mattermost API integration: list channels, read and post messages, manage threads and reactions, and monitor topics.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [conarti/mattermost-mcp](https://github.com/conarti/mattermost-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Mattermost API integration: list channels, read and post messages, manage threads and reactions, and monitor topics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "conarti - mattermost-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
