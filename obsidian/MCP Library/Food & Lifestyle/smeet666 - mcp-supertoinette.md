---
type: mcp
category: Food & Lifestyle
name: smeet666/mcp-supertoinette
repo: smeet666/mcp-supertoinette
official: false
source: https://github.com/smeet666/mcp-supertoinette
tags: [mcp, food-lifestyle]
---

# smeet666/mcp-supertoinette

> [!info] Small context
> Read Supertoinette's French recipes: ingredients, steps, difficulty, cost, resting time and wine pairings, and rescale to any number of people.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [smeet666/mcp-supertoinette](https://github.com/smeet666/mcp-supertoinette)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Read Supertoinette's French recipes: ingredients, steps, difficulty, cost, resting time and wine pairings, and rescale to any number of people.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smeet666 - mcp-supertoinette": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
