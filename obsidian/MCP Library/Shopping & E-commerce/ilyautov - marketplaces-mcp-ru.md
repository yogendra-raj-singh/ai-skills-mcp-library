---
type: mcp
category: Shopping & E-commerce
name: ilyautov/marketplaces-mcp-ru
repo: ilyautov/marketplaces-mcp-ru
official: false
source: https://github.com/ilyautov/marketplaces-mcp-ru
tags: [mcp, shopping-e-commerce]
---

# ilyautov/marketplaces-mcp-ru

> [!info] Small context
> Wildberries and Ozon Seller APIs: sales, stock, prices, finance, reviews and ads, with a read/write/destructive safety gate and multi-store switching.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [ilyautov/marketplaces-mcp-ru](https://github.com/ilyautov/marketplaces-mcp-ru)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Wildberries and Ozon Seller APIs: sales, stock, prices, finance, reviews and ads, with a read/write/destructive safety gate and multi-store switching.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ilyautov - marketplaces-mcp-ru": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
