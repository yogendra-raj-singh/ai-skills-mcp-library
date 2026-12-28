---
type: mcp
category: Travel & Maps
name: TheHiddenPandaDev/catastro_gps_mcp
repo: TheHiddenPandaDev/catastro_gps_mcp
official: true
source: https://github.com/TheHiddenPandaDev/catastro_gps_mcp
tags: [mcp, travel-maps]
---

# TheHiddenPandaDev/catastro_gps_mcp

> [!info] Small context
> Official cadastral parcels in 29 European countries plus the Basque and Navarre foral cadastres: look up by reference, point or postal address and get location, area, land use and GeoJSON outline.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [TheHiddenPandaDev/catastro_gps_mcp](https://github.com/TheHiddenPandaDev/catastro_gps_mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Location Services

## What it does
Official cadastral parcels in 29 European countries plus the Basque and Navarre foral cadastres: look up by reference, point or postal address and get location, area, land use and GeoJSON outline.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thehiddenpandadev - catastro_gps_mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
