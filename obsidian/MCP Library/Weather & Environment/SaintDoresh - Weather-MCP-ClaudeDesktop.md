---
type: mcp
category: Weather & Environment
name: SaintDoresh/Weather-MCP-ClaudeDesktop
repo: SaintDoresh/Weather-MCP-ClaudeDesktop
official: false
source: https://github.com/SaintDoresh/Weather-MCP-ClaudeDesktop.git
tags: [mcp, weather-environment]
---

# SaintDoresh/Weather-MCP-ClaudeDesktop

> [!info] Small context
> Real-time weather, forecasts and historical weather data from the OpenWeatherMap API.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [SaintDoresh/Weather-MCP-ClaudeDesktop](https://github.com/SaintDoresh/Weather-MCP-ClaudeDesktop.git)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Real-time weather, forecasts and historical weather data from the OpenWeatherMap API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "saintdoresh - weather-mcp-claudedesktop": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
