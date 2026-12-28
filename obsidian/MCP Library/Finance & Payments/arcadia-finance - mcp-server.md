---
type: mcp
category: Finance & Payments
name: arcadia-finance/mcp-server
repo: arcadia-finance/mcp-server
official: true
source: https://github.com/arcadia-finance/mcp-server
tags: [mcp, finance-payments]
---

# arcadia-finance/mcp-server

> [!info] Small context
> Manage Uniswap and Aerodrome liquidity positions with leverage, automated rebalancing, and yield optimization on Base, Unichain, and Optimism.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [arcadia-finance/mcp-server](https://github.com/arcadia-finance/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Manage Uniswap and Aerodrome liquidity positions with leverage, automated rebalancing, and yield optimization on Base, Unichain, and Optimism.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "arcadia-finance - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
