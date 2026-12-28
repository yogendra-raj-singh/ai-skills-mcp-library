---
type: mcp
category: Finance & Payments
name: coinpaprika/coinpaprika-mcp
repo: coinpaprika/coinpaprika-mcp
official: true
source: https://github.com/coinpaprika/coinpaprika-mcp
tags: [mcp, finance-payments]
---

# coinpaprika/coinpaprika-mcp

> [!info] Small context
> CoinPaprika API access: real-time prices, tickers, OHLCV, market cap and coin metadata for cryptocurrencies and exchanges.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [coinpaprika/coinpaprika-mcp](https://github.com/coinpaprika/coinpaprika-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
CoinPaprika API access: real-time prices, tickers, OHLCV, market cap and coin metadata for cryptocurrencies and exchanges.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "coinpaprika - coinpaprika-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
