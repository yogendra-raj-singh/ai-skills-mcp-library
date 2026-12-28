---
type: mcp
category: Health & Fitness
name: livetennisapi/livetennisapi-mcp
repo: livetennisapi/livetennisapi-mcp
official: false
source: https://github.com/livetennisapi/livetennisapi-mcp
tags: [mcp, health-fitness]
---

# livetennisapi/livetennisapi-mcp

> [!info] Small context
> Real-time ATP, WTA, Challenger and ITF tennis data: live scores, players, fixtures, model win probability and match-winner market prices.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [livetennisapi/livetennisapi-mcp](https://github.com/livetennisapi/livetennisapi-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Real-time ATP, WTA, Challenger and ITF tennis data: live scores, players, fixtures, model win probability and match-winner market prices.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "livetennisapi - livetennisapi-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
