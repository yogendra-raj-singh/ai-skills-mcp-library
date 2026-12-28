---
type: mcp
category: Health & Fitness
name: r-huijts/firstcycling-mcp
repo: r-huijts/firstcycling-mcp
official: false
source: https://github.com/r-huijts/firstcycling-mcp
tags: [mcp, health-fitness]
---

# r-huijts/firstcycling-mcp

> [!info] Small context
> Cycling race data from FirstCycling: start lists, race results, rider information and statistics.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [r-huijts/firstcycling-mcp](https://github.com/r-huijts/firstcycling-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Cycling race data from FirstCycling: start lists, race results, rider information and statistics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "r-huijts - firstcycling-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
