---
type: mcp
category: Food & Lifestyle
name: Pantrist-dev/pantrist-mcp
repo: Pantrist-dev/pantrist-mcp
official: true
source: https://github.com/Pantrist-dev/pantrist-mcp
tags: [mcp, food-lifestyle]
---

# Pantrist-dev/pantrist-mcp

> [!info] Small context
> Manage your Pantrist pantry, shopping lists, recipes and weekly meal plan: check off items, track stock and plan meals from saved recipes.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [Pantrist-dev/pantrist-mcp](https://github.com/Pantrist-dev/pantrist-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Other Tools and Integrations

## What it does
Manage your Pantrist pantry, shopping lists, recipes and weekly meal plan: check off items, track stock and plan meals from saved recipes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pantrist-dev - pantrist-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
