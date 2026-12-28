---
type: mcp
category: Food & Lifestyle
name: gregario/brewers-almanack
repo: gregario/brewers-almanack
official: false
source: https://github.com/gregario/brewers-almanack
tags: [mcp, food-lifestyle]
---

# gregario/brewers-almanack

> [!info] Small context
> Brewing knowledge: BJCP 2021 beer styles, hop varieties, malts, yeasts, water profiles, off-flavour diagnosis, recipe suggestions and food pairings.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [gregario/brewers-almanack](https://github.com/gregario/brewers-almanack)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Brewing knowledge: BJCP 2021 beer styles, hop varieties, malts, yeasts, water profiles, off-flavour diagnosis, recipe suggestions and food pairings.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gregario - brewers-almanack": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
