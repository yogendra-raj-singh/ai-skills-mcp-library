---
type: mcp
category: Health & Fitness
name: labeveryday/nba_mcp_server
repo: labeveryday/nba_mcp_server
official: false
source: https://github.com/labeveryday/nba_mcp_server
tags: [mcp, health-fitness]
---

# labeveryday/nba_mcp_server

> [!info] Small context
> Live and historical NBA statistics: player stats, game scores, team data and advanced analytics.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [labeveryday/nba_mcp_server](https://github.com/labeveryday/nba_mcp_server)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Live and historical NBA statistics: player stats, game scores, team data and advanced analytics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "labeveryday - nba_mcp_server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
