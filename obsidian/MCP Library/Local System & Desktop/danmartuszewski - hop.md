---
type: mcp
category: Local System & Desktop
name: danmartuszewski/hop
repo: danmartuszewski/hop
official: false
source: https://github.com/danmartuszewski/hop
tags: [mcp, local-system-desktop]
---

# danmartuszewski/hop

> [!info] Small context
> SSH connection manager with a TUI dashboard for discovering, searching and running commands on remote hosts.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [danmartuszewski/hop](https://github.com/danmartuszewski/hop)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
SSH connection manager with a TUI dashboard for discovering, searching and running commands on remote hosts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "danmartuszewski - hop": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
