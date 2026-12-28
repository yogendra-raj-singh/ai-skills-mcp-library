---
type: mcp
category: Travel & Maps
name: r-huijts/ns-mcp-server
repo: r-huijts/ns-mcp-server
official: false
source: https://github.com/r-huijts/ns-mcp-server
tags: [mcp, travel-maps]
---

# r-huijts/ns-mcp-server

> [!info] Small context
> Dutch Railways (NS) travel information, schedules and real-time updates.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [r-huijts/ns-mcp-server](https://github.com/r-huijts/ns-mcp-server)
- **Official / reference server:** —
- **Listed under:** Travel & Transportation

## What it does
Dutch Railways (NS) travel information, schedules and real-time updates.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "r-huijts - ns-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
