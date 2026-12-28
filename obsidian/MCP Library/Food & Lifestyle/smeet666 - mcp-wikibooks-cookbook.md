---
type: mcp
category: Food & Lifestyle
name: smeet666/mcp-wikibooks-cookbook
repo: smeet666/mcp-wikibooks-cookbook
official: false
source: https://github.com/smeet666/mcp-wikibooks-cookbook
tags: [mcp, food-lifestyle]
---

# smeet666/mcp-wikibooks-cookbook

> [!info] Small context
> Search recipes in the English Wikibooks Cookbook, read ingredients and steps, and rescale quantities.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [smeet666/mcp-wikibooks-cookbook](https://github.com/smeet666/mcp-wikibooks-cookbook)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search recipes in the English Wikibooks Cookbook, read ingredients and steps, and rescale quantities.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smeet666 - mcp-wikibooks-cookbook": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
