---
type: mcp
category: Food & Lifestyle
name: FoodXDevelopment/foodblock-mcp
repo: FoodXDevelopment/foodblock
official: false
source: https://github.com/FoodXDevelopment/foodblock
tags: [mcp, food-lifestyle]
---

# FoodXDevelopment/foodblock-mcp

> [!info] Small context
> Turn plain-English food descriptions into structured, content-addressed data blocks for ingredients, products, places, actors and more.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [FoodXDevelopment/foodblock-mcp](https://github.com/FoodXDevelopment/foodblock)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Turn plain-English food descriptions into structured, content-addressed data blocks for ingredients, products, places, actors and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "foodxdevelopment - foodblock-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
