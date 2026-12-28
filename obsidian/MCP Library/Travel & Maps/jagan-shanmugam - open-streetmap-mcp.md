---
type: mcp
category: Travel & Maps
name: jagan-shanmugam/open-streetmap-mcp
repo: jagan-shanmugam/open-streetmap-mcp
official: false
source: https://github.com/jagan-shanmugam/open-streetmap-mcp
tags: [mcp, travel-maps]
---

# jagan-shanmugam/open-streetmap-mcp

> [!info] Small context
> OpenStreetMap location-based services and geospatial data.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [jagan-shanmugam/open-streetmap-mcp](https://github.com/jagan-shanmugam/open-streetmap-mcp)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
OpenStreetMap location-based services and geospatial data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jagan-shanmugam - open-streetmap-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
