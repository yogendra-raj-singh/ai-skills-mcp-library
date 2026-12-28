---
type: mcp
category: Finance & Payments
name: coinpaprika/dexpaprika-mcp
repo: coinpaprika/dexpaprika-mcp
official: true
source: https://github.com/coinpaprika/dexpaprika-mcp
tags: [mcp, finance-payments]
---

# coinpaprika/dexpaprika-mcp

> [!info] Small context
> DexPaprika API access: real-time DEX token prices, liquidity pool data and historical OHLCV across many chains.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [coinpaprika/dexpaprika-mcp](https://github.com/coinpaprika/dexpaprika-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
DexPaprika API access: real-time DEX token prices, liquidity pool data and historical OHLCV across many chains.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "coinpaprika - dexpaprika-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
