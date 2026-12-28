---
type: mcp
category: Weather & Environment
name: isdaniel/mcp_weather_server
repo: isdaniel/mcp_weather_server
official: false
source: https://github.com/isdaniel/mcp_weather_server
tags: [mcp, weather-environment]
---

# isdaniel/mcp_weather_server

> [!info] Small context
> Get weather information from the Open-Meteo API.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [isdaniel/mcp_weather_server](https://github.com/isdaniel/mcp_weather_server)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Get weather information from the Open-Meteo API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "isdaniel - mcp_weather_server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
