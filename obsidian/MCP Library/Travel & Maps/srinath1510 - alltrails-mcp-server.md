---
type: mcp
category: Travel & Maps
name: srinath1510/alltrails-mcp-server
repo: srinath1510/alltrails-mcp-server
official: false
source: https://github.com/srinath1510/alltrails-mcp-server
tags: [mcp, travel-maps]
---

# srinath1510/alltrails-mcp-server

> [!info] Small context
> Search AllTrails hiking trails and get detailed trail information.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [srinath1510/alltrails-mcp-server](https://github.com/srinath1510/alltrails-mcp-server)
- **Official / reference server:** —
- **Listed under:** Travel & Transportation

## What it does
Search AllTrails hiking trails and get detailed trail information.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "srinath1510 - alltrails-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
