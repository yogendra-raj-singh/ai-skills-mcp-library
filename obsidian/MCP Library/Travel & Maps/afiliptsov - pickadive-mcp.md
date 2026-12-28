---
type: mcp
category: Travel & Maps
name: afiliptsov/pickadive-mcp
repo: afiliptsov/pickadive-mcp
official: true
source: https://github.com/afiliptsov/pickadive-mcp
tags: [mcp, travel-maps]
---

# afiliptsov/pickadive-mcp

> [!info] Small context
> Scuba dive planning: ranked dive-forecast windows, month-by-month climatology, marine-life seasonality from GBIF sightings and dive site facts.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [afiliptsov/pickadive-mcp](https://github.com/afiliptsov/pickadive-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Scuba dive planning: ranked dive-forecast windows, month-by-month climatology, marine-life seasonality from GBIF sightings and dive site facts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "afiliptsov - pickadive-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
