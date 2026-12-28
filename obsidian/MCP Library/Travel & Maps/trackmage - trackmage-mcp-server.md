---
type: mcp
category: Travel & Maps
name: trackmage/trackmage-mcp-server
repo: trackmage/trackmage-mcp-server
official: false
source: https://github.com/trackmage/trackmage-mcp-server
tags: [mcp, travel-maps]
---

# trackmage/trackmage-mcp-server

> [!info] Small context
> Shipment tracking and logistics management via the TrackMage API.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [trackmage/trackmage-mcp-server](https://github.com/trackmage/trackmage-mcp-server)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Shipment tracking and logistics management via the TrackMage API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "trackmage - trackmage-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
