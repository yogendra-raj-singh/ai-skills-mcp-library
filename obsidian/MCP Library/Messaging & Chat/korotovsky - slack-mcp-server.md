---
type: mcp
category: Messaging & Chat
name: korotovsky/slack-mcp-server
repo: korotovsky/slack-mcp-server
official: false
source: https://github.com/korotovsky/slack-mcp-server
tags: [mcp, messaging-chat]
---

# korotovsky/slack-mcp-server

> [!info] Small context
> Slack workspace integration.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [korotovsky/slack-mcp-server](https://github.com/korotovsky/slack-mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Slack workspace integration.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "korotovsky - slack-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
