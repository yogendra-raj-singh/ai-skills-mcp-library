---
type: mcp
category: Weather & Environment
name: atmospore/atmospore-mcp
repo: atmospore/atmospore-mcp
official: false
source: https://github.com/atmospore/atmospore-mcp
tags: [mcp, weather-environment]
---

# atmospore/atmospore-mcp

> [!info] Small context
> Seven-day, per-species pollen forecasts for any location via the Atmospore API.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [atmospore/atmospore-mcp](https://github.com/atmospore/atmospore-mcp)
- **Official / reference server:** —
- **Listed under:** Environment & Nature

## What it does
Seven-day, per-species pollen forecasts for any location via the Atmospore API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "atmospore - atmospore-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
