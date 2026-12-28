---
type: mcp
category: Weather & Environment
name: devilcoder01/weather-mcp-server
repo: devilcoder01/weather-mcp-server
official: false
source: https://github.com/devilcoder01/weather-mcp-server
tags: [mcp, weather-environment]
---

# devilcoder01/weather-mcp-server

> [!info] Small context
> Real-time weather forecasts and current conditions for any location via WeatherAPI.com.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [devilcoder01/weather-mcp-server](https://github.com/devilcoder01/weather-mcp-server)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Real-time weather forecasts and current conditions for any location via WeatherAPI.com.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "devilcoder01 - weather-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
