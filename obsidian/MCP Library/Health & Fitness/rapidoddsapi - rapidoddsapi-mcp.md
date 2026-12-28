---
type: mcp
category: Health & Fitness
name: rapidoddsapi/rapidoddsapi-mcp
repo: rapidoddsapi/rapidoddsapi-mcp
official: true
source: https://github.com/rapidoddsapi/rapidoddsapi-mcp
tags: [mcp, health-fitness]
---

# rapidoddsapi/rapidoddsapi-mcp

> [!info] Small context
> Bookmaker odds from 100+ sportsbooks (AU, US, EU) via RapidOddsAPI: odds comparison, futures, arbitrage and value bet finders, live scores and player stats.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [rapidoddsapi/rapidoddsapi-mcp](https://github.com/rapidoddsapi/rapidoddsapi-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Sports

## What it does
Bookmaker odds from 100+ sportsbooks (AU, US, EU) via RapidOddsAPI: odds comparison, futures, arbitrage and value bet finders, live scores and player stats.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rapidoddsapi - rapidoddsapi-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
