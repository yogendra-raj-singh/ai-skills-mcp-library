---
type: mcp
category: Travel & Maps
name: Off-Nadir-Lab/offnadir-delta-mcp
repo: Off-Nadir-Lab/offnadir-delta-mcp
official: true
source: https://github.com/Off-Nadir-Lab/offnadir-delta-mcp
tags: [mcp, travel-maps]
---

# Off-Nadir-Lab/offnadir-delta-mcp

> [!info] Small context
> Live geolocated world-event intelligence and a daily world brief: event signals, hotspots, Sentinel satellite imagery and an OSINT/GEOINT analyst.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [Off-Nadir-Lab/offnadir-delta-mcp](https://github.com/Off-Nadir-Lab/offnadir-delta-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Location Services

## What it does
Live geolocated world-event intelligence and a daily world brief: event signals, hotspots, Sentinel satellite imagery and an OSINT/GEOINT analyst.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "off-nadir-lab - offnadir-delta-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
