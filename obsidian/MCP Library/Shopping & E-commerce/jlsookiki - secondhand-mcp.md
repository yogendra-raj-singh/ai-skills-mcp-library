---
type: mcp
category: Shopping & E-commerce
name: jlsookiki/secondhand-mcp
repo: jlsookiki/secondhand-mcp
official: false
source: https://github.com/jlsookiki/secondhand-mcp
tags: [mcp, shopping-e-commerce]
---

# jlsookiki/secondhand-mcp

> [!info] Small context
> Search Facebook Marketplace, eBay, Depop and Poshmark for secondhand items, filtering by price, condition, size and color, with full listing details.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [jlsookiki/secondhand-mcp](https://github.com/jlsookiki/secondhand-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Search Facebook Marketplace, eBay, Depop and Poshmark for secondhand items, filtering by price, condition, size and color, with full listing details.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jlsookiki - secondhand-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
