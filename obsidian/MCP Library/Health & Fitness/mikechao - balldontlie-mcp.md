---
type: mcp
category: Health & Fitness
name: mikechao/balldontlie-mcp
repo: mikechao/balldontlie-mcp
official: false
source: https://github.com/mikechao/balldontlie-mcp
tags: [mcp, health-fitness]
---

# mikechao/balldontlie-mcp

> [!info] Small context
> Player, team and game information for the NBA, NFL and MLB via the balldontlie API.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [mikechao/balldontlie-mcp](https://github.com/mikechao/balldontlie-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Player, team and game information for the NBA, NFL and MLB via the balldontlie API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mikechao - balldontlie-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
