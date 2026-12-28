---
type: mcp
category: Weather & Environment
name: rossshannon/Weekly-Weather-mcp
repo: rossshannon/weekly-weather-mcp
official: false
source: https://github.com/rossshannon/weekly-weather-mcp.git
tags: [mcp, weather-environment]
---

# rossshannon/Weekly-Weather-mcp

> [!info] Small context
> Detailed seven-day weather forecasts for anywhere in the world.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [rossshannon/Weekly-Weather-mcp](https://github.com/rossshannon/weekly-weather-mcp.git)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Detailed seven-day weather forecasts for anywhere in the world.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rossshannon - weekly-weather-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
