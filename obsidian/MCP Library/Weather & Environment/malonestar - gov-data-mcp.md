---
type: mcp
category: Weather & Environment
name: malonestar/gov-data-mcp
repo: malonestar/gov-data-mcp
official: false
source: https://github.com/malonestar/gov-data-mcp
tags: [mcp, weather-environment]
---

# malonestar/gov-data-mcp

> [!info] Small context
> US government open data from EPA, FEMA, USGS, NOAA, FAA, USACE, FDIC, HUD, NRCS, county assessor rolls and state licensing boards.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [malonestar/gov-data-mcp](https://github.com/malonestar/gov-data-mcp)
- **Official / reference server:** —
- **Listed under:** Environment & Nature

## What it does
US government open data from EPA, FEMA, USGS, NOAA, FAA, USACE, FDIC, HUD, NRCS, county assessor rolls and state licensing boards.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "malonestar - gov-data-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
