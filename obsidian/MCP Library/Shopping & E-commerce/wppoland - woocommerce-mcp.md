---
type: mcp
category: Shopping & E-commerce
name: wppoland/woocommerce-mcp
repo: wppoland/woocommerce-mcp
official: false
source: https://github.com/wppoland/woocommerce-mcp
tags: [mcp, shopping-e-commerce]
---

# wppoland/woocommerce-mcp

> [!info] Small context
> Read-only WordPress and WooCommerce access via REST APIs: search products, product details, recent orders, sales reports and blog-post search.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [wppoland/woocommerce-mcp](https://github.com/wppoland/woocommerce-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Read-only WordPress and WooCommerce access via REST APIs: search products, product details, recent orders, sales reports and blog-post search.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "wppoland - woocommerce-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
