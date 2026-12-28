---
type: mcp
category: Shopping & E-commerce
name: HasData/walmart-mcp
repo: HasData/walmart-mcp
official: false
source: https://github.com/HasData/walmart-mcp
tags: [mcp, shopping-e-commerce]
---

# HasData/walmart-mcp

> [!info] Small context
> Walmart data as JSON: search results, product pages with the buy-box seller and customer reviews from Walmart US and Canada.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [HasData/walmart-mcp](https://github.com/HasData/walmart-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Walmart data as JSON: search results, product pages with the buy-box seller and customer reviews from Walmart US and Canada.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hasdata - walmart-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
