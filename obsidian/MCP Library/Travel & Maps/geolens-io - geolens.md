---
type: mcp
category: Travel & Maps
name: geolens-io/geolens
repo: geolens-io/geolens
official: true
source: https://github.com/geolens-io/geolens/tree/main/mcp
tags: [mcp, travel-maps]
---

# geolens-io/geolens

> [!info] Small context
> Read-only access to a self-hosted GeoLens geospatial catalog: dataset search, schemas, GeoJSON features, saved maps and sandboxed SQL over PostGIS.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [geolens-io/geolens](https://github.com/geolens-io/geolens/tree/main/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Location Services

## What it does
Read-only access to a self-hosted GeoLens geospatial catalog: dataset search, schemas, GeoJSON features, saved maps and sandboxed SQL over PostGIS.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "geolens-io - geolens": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
