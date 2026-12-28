---
type: mcp
category: Food & Lifestyle
name: Younghef/nutriref-api
repo: Younghef/nutriref-api
official: false
source: https://github.com/Younghef/nutriref-api
tags: [mcp, food-lifestyle]
---

# Younghef/nutriref-api

> [!info] Small context
> USDA FoodData Central nutrition data, paid per call via x402 (USDC on Base): food search, details, comparisons and recipes.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [Younghef/nutriref-api](https://github.com/Younghef/nutriref-api)
- **Official / reference server:** —
- **Listed under:** Data Platforms

## What it does
USDA FoodData Central nutrition data, paid per call via x402 (USDC on Base): food search, details, comparisons and recipes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "younghef - nutriref-api": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
