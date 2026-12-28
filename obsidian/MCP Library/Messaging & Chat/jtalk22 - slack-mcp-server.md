---
type: mcp
category: Messaging & Chat
name: jtalk22/slack-mcp-server
repo: jtalk22/slack-mcp-server
official: false
source: https://github.com/jtalk22/slack-mcp-server
tags: [mcp, messaging-chat]
---

# jtalk22/slack-mcp-server

> [!info] Small context
> Slack DMs, channels, threads and search without an OAuth app or admin approval.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [jtalk22/slack-mcp-server](https://github.com/jtalk22/slack-mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Slack DMs, channels, threads and search without an OAuth app or admin approval.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jtalk22 - slack-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
