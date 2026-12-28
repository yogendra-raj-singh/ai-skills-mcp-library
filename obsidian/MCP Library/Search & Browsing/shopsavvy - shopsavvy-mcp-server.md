---
type: mcp
category: Search & Browsing
name: shopsavvy/shopsavvy-mcp-server
repo: shopsavvy/shopsavvy-mcp-server
official: true
source: https://github.com/shopsavvy/shopsavvy-mcp-server
tags: [mcp, search-browsing]
---

# shopsavvy/shopsavvy-mcp-server

> [!info] Small context
> ShopSavvy product and price data: search by barcode, ASIN or URL, get product details, compare retailer prices and track price history.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [shopsavvy/shopsavvy-mcp-server](https://github.com/shopsavvy/shopsavvy-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
ShopSavvy product and price data: search by barcode, ASIN or URL, get product details, compare retailer prices and track price history.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "shopsavvy - shopsavvy-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
