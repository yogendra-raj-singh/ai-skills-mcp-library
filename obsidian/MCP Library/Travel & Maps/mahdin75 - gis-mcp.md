---
type: mcp
category: Travel & Maps
name: mahdin75/gis-mcp
repo: mahdin75/gis-mcp
official: false
source: https://github.com/mahdin75/gis-mcp
tags: [mcp, travel-maps]
---

# mahdin75/gis-mcp

> [!info] Small context
> Geospatial operations and transformations using GIS libraries.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [mahdin75/gis-mcp](https://github.com/mahdin75/gis-mcp)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Geospatial operations and transformations using GIS libraries.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mahdin75 - gis-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
