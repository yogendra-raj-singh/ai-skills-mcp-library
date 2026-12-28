---
type: mcp
category: Food & Lifestyle
name: AIDataNordic/Food-Recipe-MCP
repo: AIDataNordic/Food-Recipe-MCP
official: false
source: https://github.com/AIDataNordic/Food-Recipe-MCP
tags: [mcp, food-lifestyle]
---

# AIDataNordic/Food-Recipe-MCP

> [!info] Small context
> Semantic search over Food.com recipes with hybrid dense and sparse retrieval and reranking, filterable by diet, cooking time and difficulty.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [AIDataNordic/Food-Recipe-MCP](https://github.com/AIDataNordic/Food-Recipe-MCP)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Semantic search over Food.com recipes with hybrid dense and sparse retrieval and reranking, filterable by diet, cooking time and difficulty.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "aidatanordic - food-recipe-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
