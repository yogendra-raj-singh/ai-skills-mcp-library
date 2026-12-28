---
type: mcp
category: Shopping & E-commerce
name: PCDCK/ozon-mcp
repo: PCDCK/ozon-mcp
official: false
source: https://github.com/PCDCK/ozon-mcp
tags: [mcp, shopping-e-commerce]
---

# PCDCK/ozon-mcp

> [!info] Small context
> Ozon Seller and Performance APIs with auto-pagination, rate-limit handling and analytical workflows for stock-out risk, content audits and prices.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [PCDCK/ozon-mcp](https://github.com/PCDCK/ozon-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Ozon Seller and Performance APIs with auto-pagination, rate-limit handling and analytical workflows for stock-out risk, content audits and prices.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pcdck - ozon-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
