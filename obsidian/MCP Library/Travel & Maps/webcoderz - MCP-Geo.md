---
type: mcp
category: Travel & Maps
name: webcoderz/MCP-Geo
repo: webcoderz/MCP-Geo
official: false
source: https://github.com/webcoderz/MCP-Geo
tags: [mcp, travel-maps]
---

# webcoderz/MCP-Geo

> [!info] Small context
> Geocoding via Nominatim, ArcGIS and Bing.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [webcoderz/MCP-Geo](https://github.com/webcoderz/MCP-Geo)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Geocoding via Nominatim, ArcGIS and Bing.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "webcoderz - mcp-geo": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
