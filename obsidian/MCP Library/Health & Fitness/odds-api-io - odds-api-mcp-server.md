---
type: mcp
category: Health & Fitness
name: odds-api-io/odds-api-mcp-server
repo: odds-api-io/odds-api-mcp-server
official: true
source: https://github.com/odds-api-io/odds-api-mcp-server
tags: [mcp, health-fitness]
---

# odds-api-io/odds-api-mcp-server

> [!info] Small context
> Official [Odds-API.io](https://odds-api.io) server: real-time and historical sports betting odds from 365+ bookmakers across 34 sports, with events, value bets, arbitrage and dropping odds.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [odds-api-io/odds-api-mcp-server](https://github.com/odds-api-io/odds-api-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Sports

## What it does
Official [Odds-API.io](https://odds-api.io) server: real-time and historical sports betting odds from 365+ bookmakers across 34 sports, with events, value bets, arbitrage and dropping odds.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "odds-api-io - odds-api-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
