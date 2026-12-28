---
type: mcp
category: Weather & Environment
name: ambeelabs/ambee-mcp
repo: ambeelabs/ambee-mcp
official: true
source: https://github.com/ambeelabs/ambee-mcp
tags: [mcp, weather-environment]
---

# ambeelabs/ambee-mcp

> [!info] Small context
> Live air quality, pollen and weather data from Ambee.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [ambeelabs/ambee-mcp](https://github.com/ambeelabs/ambee-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Environment & Nature

## What it does
Live air quality, pollen and weather data from Ambee.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ambeelabs - ambee-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
