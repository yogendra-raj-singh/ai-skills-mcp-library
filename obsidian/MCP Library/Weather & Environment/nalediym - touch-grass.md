---
type: mcp
category: Weather & Environment
name: nalediym/touch-grass
repo: nalediym/touch-grass
official: false
source: https://github.com/nalediym/touch-grass
tags: [mcp, weather-environment]
---

# nalediym/touch-grass

> [!info] Small context
> Nudges you to take outdoor breaks based on local weather, sunset timing and session streaks, with activity suggestions and stats.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [nalediym/touch-grass](https://github.com/nalediym/touch-grass)
- **Official / reference server:** —
- **Listed under:** Environment & Nature

## What it does
Nudges you to take outdoor breaks based on local weather, sunset timing and session streaks, with activity suggestions and stats.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nalediym - touch-grass": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
