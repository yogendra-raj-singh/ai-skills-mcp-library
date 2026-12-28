---
type: mcp
category: Food & Lifestyle
name: bguillow-rgb/percolate-mcp
repo: bguillow-rgb/percolate-mcp
official: true
source: https://github.com/bguillow-rgb/percolate-mcp
tags: [mcp, food-lifestyle]
---

# bguillow-rgb/percolate-mcp

> [!info] Small context
> Read-only Percolate specialty coffee database: search coffees with tasting profiles, get per-coffee brew recipes, compare coffees and get brew suggestions.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [bguillow-rgb/percolate-mcp](https://github.com/bguillow-rgb/percolate-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Other Tools and Integrations

## What it does
Read-only Percolate specialty coffee database: search coffees with tasting profiles, get per-coffee brew recipes, compare coffees and get brew suggestions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bguillow-rgb - percolate-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
