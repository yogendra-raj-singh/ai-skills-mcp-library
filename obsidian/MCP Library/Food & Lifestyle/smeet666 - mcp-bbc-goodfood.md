---
type: mcp
category: Food & Lifestyle
name: smeet666/mcp-bbc-goodfood
repo: smeet666/mcp-bbc-goodfood
official: false
source: https://github.com/smeet666/mcp-bbc-goodfood
tags: [mcp, food-lifestyle]
---

# smeet666/mcp-bbc-goodfood

> [!info] Small context
> Search BBC Good Food recipes, read them in the original or US version, see accepted search facet values and rescale to any number of people.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [smeet666/mcp-bbc-goodfood](https://github.com/smeet666/mcp-bbc-goodfood)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search BBC Good Food recipes, read them in the original or US version, see accepted search facet values and rescale to any number of people.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smeet666 - mcp-bbc-goodfood": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
