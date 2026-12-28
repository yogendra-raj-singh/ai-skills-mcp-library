---
type: mcp
category: Weather & Environment
name: TimLukaHorstmann/mcp-weather
repo: TimLukaHorstmann/mcp-weather
official: false
source: https://github.com/TimLukaHorstmann/mcp-weather
tags: [mcp, weather-environment]
---

# TimLukaHorstmann/mcp-weather

> [!info] Small context
> Weather forecasts via the AccuWeather API.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [TimLukaHorstmann/mcp-weather](https://github.com/TimLukaHorstmann/mcp-weather)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Weather forecasts via the AccuWeather API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "timlukahorstmann - mcp-weather": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
