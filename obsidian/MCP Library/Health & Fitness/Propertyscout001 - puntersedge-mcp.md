---
type: mcp
category: Health & Fitness
name: Propertyscout001/puntersedge-mcp
repo: Propertyscout001/puntersedge-mcp
official: true
source: https://github.com/Propertyscout001/puntersedge-mcp
tags: [mcp, health-fitness]
---

# Propertyscout001/puntersedge-mcp

> [!info] Small context
> Live Australian racing and sports odds from 14 AU bookmakers for AI assistants: next races with every bookmaker's price per runner, best price, settled results and market movers, each price stamped with its age.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [Propertyscout001/puntersedge-mcp](https://github.com/Propertyscout001/puntersedge-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Sports

## What it does
Live Australian racing and sports odds from 14 AU bookmakers for AI assistants: next races with every bookmaker's price per runner, best price, settled results and market movers, each price stamped with its age.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "propertyscout001 - puntersedge-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
