---
type: mcp
category: Shopping & E-commerce
name: forgemeshlabs/shopscout-mcp
repo: forgemeshlabs/shopscout-mcp
official: true
source: https://github.com/forgemeshlabs/shopscout-mcp
tags: [mcp, shopping-e-commerce]
---

# forgemeshlabs/shopscout-mcp

> [!info] Small context
> Let your agent shop and compare: Shopify catalog search, offer ranking and shipping-plan comparison, $0.01 USDC per call via x402 on Base.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [forgemeshlabs/shopscout-mcp](https://github.com/forgemeshlabs/shopscout-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** E-Commerce

## What it does
Let your agent shop and compare: Shopify catalog search, offer ranking and shipping-plan comparison, $0.01 USDC per call via x402 on Base.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "forgemeshlabs - shopscout-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
