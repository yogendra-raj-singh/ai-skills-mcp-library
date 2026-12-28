---
type: mcp
category: Weather & Environment
name: Perufitlife/aviation-mcp
repo: Perufitlife/aviation-mcp
official: false
source: https://github.com/Perufitlife/aviation-mcp
tags: [mcp, weather-environment]
---

# Perufitlife/aviation-mcp

> [!info] Small context
> Aviation data: decoded METAR weather by ICAO code, airport and aircraft specs, an aviation glossary and FAA-style practice questions.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [Perufitlife/aviation-mcp](https://github.com/Perufitlife/aviation-mcp)
- **Official / reference server:** —
- **Listed under:** Travel & Transportation

## What it does
Aviation data: decoded METAR weather by ICAO code, airport and aircraft specs, an aviation glossary and FAA-style practice questions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "perufitlife - aviation-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
