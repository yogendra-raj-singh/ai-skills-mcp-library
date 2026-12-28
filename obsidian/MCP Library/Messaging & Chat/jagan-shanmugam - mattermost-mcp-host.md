---
type: mcp
category: Messaging & Chat
name: jagan-shanmugam/mattermost-mcp-host
repo: jagan-shanmugam/mattermost-mcp-host
official: false
source: https://github.com/jagan-shanmugam/mattermost-mcp-host
tags: [mcp, messaging-chat]
---

# jagan-shanmugam/mattermost-mcp-host

> [!info] Small context
> Access Mattermost teams, channels and messages, plus an MCP host running as a Mattermost bot that can use configured MCP servers.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [jagan-shanmugam/mattermost-mcp-host](https://github.com/jagan-shanmugam/mattermost-mcp-host)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Access Mattermost teams, channels and messages, plus an MCP host running as a Mattermost bot that can use configured MCP servers.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jagan-shanmugam - mattermost-mcp-host": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
