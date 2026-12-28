---
type: mcp
category: Smart Home & IoT
name: zornade/zornade-mcp
repo: zornade/zornade-mcp
official: false
source: https://github.com/zornade/zornade-mcp
tags: [mcp, smart-home-iot]
---

# zornade/zornade-mcp

> [!info] Small context
> Italian cadastral, geospatial and real estate data: address geocoding, parcel profiles (risk, solar potential, valuations, POIs) and parcel lookup.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [zornade/zornade-mcp](https://github.com/zornade/zornade-mcp)
- **Official / reference server:** —
- **Listed under:** Real Estate

## What it does
Italian cadastral, geospatial and real estate data: address geocoding, parcel profiles (risk, solar potential, valuations, POIs) and parcel lookup.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "zornade - zornade-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
