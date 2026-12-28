---
type: mcp
category: Travel & Maps
name: vibecodebeast/swath-mcp
repo: vibecodebeast/swath-mcp
official: true
source: https://github.com/vibecodebeast/swath-mcp
tags: [mcp, travel-maps]
---

# vibecodebeast/swath-mcp

> [!info] Small context
> Radar-verified hail and wind storm detection for the continental US: NOAA MRMS swaths, per-address storm history, area alerts, reports and maps.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [vibecodebeast/swath-mcp](https://github.com/vibecodebeast/swath-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Location Services

## What it does
Radar-verified hail and wind storm detection for the continental US: NOAA MRMS swaths, per-address storm history, area alerts, reports and maps.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vibecodebeast - swath-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
