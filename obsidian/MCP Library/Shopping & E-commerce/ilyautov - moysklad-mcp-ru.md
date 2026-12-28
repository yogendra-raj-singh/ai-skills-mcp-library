---
type: mcp
category: Shopping & E-commerce
name: ilyautov/moysklad-mcp-ru
repo: ilyautov/moysklad-mcp-ru
official: false
source: https://github.com/ilyautov/moysklad-mcp-ru
tags: [mcp, shopping-e-commerce]
---

# ilyautov/moysklad-mcp-ru

> [!info] Small context
> MoySklad cloud ERP for Russian retail and wholesale: stock, products, orders, counterparties and reports, plus confirmation-gated document writes.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [ilyautov/moysklad-mcp-ru](https://github.com/ilyautov/moysklad-mcp-ru)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
MoySklad cloud ERP for Russian retail and wholesale: stock, products, orders, counterparties and reports, plus confirmation-gated document writes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ilyautov - moysklad-mcp-ru": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
