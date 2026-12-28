---
type: mcp
category: Shopping & E-commerce
name: melbis/melbis-shop
repo: melbis/melbis-shop
official: true
source: https://github.com/melbis/melbis-shop
tags: [mcp, shopping-e-commerce]
---

# melbis/melbis-shop

> [!info] Small context
> Work in a self-hosted Melbis Shop store as a staff user: project files with version history, database, catalog trees, product files and storefront pages.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [melbis/melbis-shop](https://github.com/melbis/melbis-shop)
- **Official / reference server:** ✅ yes
- **Listed under:** E-Commerce

## What it does
Work in a self-hosted Melbis Shop store as a staff user: project files with version history, database, catalog trees, product files and storefront pages.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "melbis - melbis-shop": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
