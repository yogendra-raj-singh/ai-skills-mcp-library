---
type: mcp
category: Food & Lifestyle
name: smeet666/mcp-recipes
repo: smeet666/mcp-recipes
official: false
source: https://github.com/smeet666/mcp-recipes
tags: [mcp, food-lifestyle]
---

# smeet666/mcp-recipes

> [!info] Small context
> Query Marmiton and the Wikibooks Cookbook together to compare recipes, and scale French and English ingredient lists, flagging what cannot be scaled.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [smeet666/mcp-recipes](https://github.com/smeet666/mcp-recipes)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Query Marmiton and the Wikibooks Cookbook together to compare recipes, and scale French and English ingredient lists, flagging what cannot be scaled.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smeet666 - mcp-recipes": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
