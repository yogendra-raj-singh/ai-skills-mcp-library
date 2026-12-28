---
type: mcp
category: Weather & Environment
name: ThinAirTelematics/thinair-geo
repo: ThinAirTelematics/thinair-geo
official: false
source: https://github.com/ThinAirTelematics/thinair-geo
tags: [mcp, weather-environment]
---

# ThinAirTelematics/thinair-geo

> [!info] Small context
> Global location and routing: geocoding, truck routing with hazmat and dimension constraints, traffic, weather, isochrones and place search.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [ThinAirTelematics/thinair-geo](https://github.com/ThinAirTelematics/thinair-geo)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Global location and routing: geocoding, truck routing with hazmat and dimension constraints, traffic, weather, isochrones and place search.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thinairtelematics - thinair-geo": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
