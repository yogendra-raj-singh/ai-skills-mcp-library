---
type: mcp
category: Food & Lifestyle
name: smeet666/mcp-marmiton
repo: smeet666/mcp-marmiton
official: false
source: https://github.com/smeet666/mcp-marmiton
tags: [mcp, food-lifestyle]
---

# smeet666/mcp-marmiton

> [!info] Small context
> Search Marmiton recipes, read ingredients and steps, and rescale quantities to any number of servings.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [smeet666/mcp-marmiton](https://github.com/smeet666/mcp-marmiton)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search Marmiton recipes, read ingredients and steps, and rescale quantities to any number of servings.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smeet666 - mcp-marmiton": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
