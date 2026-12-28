---
type: mcp
category: Weather & Environment
name: aliafsahnoudeh/wildfire-mcp-server
repo: aliafsahnoudeh/wildfire-mcp-server
official: false
source: https://github.com/aliafsahnoudeh/wildfire-mcp-server
tags: [mcp, weather-environment]
---

# aliafsahnoudeh/wildfire-mcp-server

> [!info] Small context
> Detect, monitor and analyze potential wildfires globally using NASA FIRMS, OpenWeatherMap and Google Earth Engine data.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [aliafsahnoudeh/wildfire-mcp-server](https://github.com/aliafsahnoudeh/wildfire-mcp-server)
- **Official / reference server:** —
- **Listed under:** Environment & Nature

## What it does
Detect, monitor and analyze potential wildfires globally using NASA FIRMS, OpenWeatherMap and Google Earth Engine data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "aliafsahnoudeh - wildfire-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
