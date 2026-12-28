---
type: mcp
category: Shopping & E-commerce
name: pepabo/colormeshop-mcp
repo: pepabo/colormeshop-mcp
official: true
source: https://github.com/pepabo/colormeshop-mcp
tags: [mcp, shopping-e-commerce]
---

# pepabo/colormeshop-mcp

> [!info] Small context
> Manage orders, products, inventory, customers, coupons and shop settings on Color Me Shop (GMO Pepabo), a Japanese e-commerce platform.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [pepabo/colormeshop-mcp](https://github.com/pepabo/colormeshop-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** E-Commerce

## What it does
Manage orders, products, inventory, customers, coupons and shop settings on Color Me Shop (GMO Pepabo), a Japanese e-commerce platform.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pepabo - colormeshop-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
