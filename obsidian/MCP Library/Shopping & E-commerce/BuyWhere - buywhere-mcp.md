---
type: mcp
category: Shopping & E-commerce
name: BuyWhere/buywhere-mcp
repo: BuyWhere/buywhere-mcp
official: false
source: https://github.com/BuyWhere/buywhere-mcp
tags: [mcp, shopping-e-commerce]
---

# BuyWhere/buywhere-mcp

> [!info] Small context
> Cross-border e-commerce product catalog: search products across Singapore, Southeast Asia and US markets with price comparison and deal discovery.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [BuyWhere/buywhere-mcp](https://github.com/BuyWhere/buywhere-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Cross-border e-commerce product catalog: search products across Singapore, Southeast Asia and US markets with price comparison and deal discovery.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "buywhere - buywhere-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
