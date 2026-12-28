---
type: mcp
category: Shopping & E-commerce
name: ncosic/logimu-shopping-mcp
repo: ncosic/logimu-shopping-mcp
official: false
source: https://github.com/ncosic/logimu-shopping-mcp
tags: [mcp, shopping-e-commerce]
---

# ncosic/logimu-shopping-mcp

> [!info] Small context
> Amazon (US, UK, DE, CA, AU) and Walmart shopping data: ranked product shortlists, current prices, stock, ratings and 30-day price and BSR history.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [ncosic/logimu-shopping-mcp](https://github.com/ncosic/logimu-shopping-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Amazon (US, UK, DE, CA, AU) and Walmart shopping data: ranked product shortlists, current prices, stock, ratings and 30-day price and BSR history.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ncosic - logimu-shopping-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
