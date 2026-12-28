---
type: mcp
category: Shopping & E-commerce
name: TheBestCo/bestprice-mcp
repo: TheBestCo/bestprice-mcp
official: false
source: https://github.com/TheBestCo/bestprice-mcp
tags: [mcp, shopping-e-commerce]
---

# TheBestCo/bestprice-mcp

> [!info] Small context
> Read-only Greek price comparison from BestPrice: product search, offer comparison and price history.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [TheBestCo/bestprice-mcp](https://github.com/TheBestCo/bestprice-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Read-only Greek price comparison from BestPrice: product search, offer comparison and price history.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thebestco - bestprice-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
