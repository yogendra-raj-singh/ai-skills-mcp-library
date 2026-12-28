---
type: mcp
category: Finance & Payments
name: predictionmarketspicks/mcp
repo: predictionmarketspicks/mcp
official: true
source: https://github.com/predictionmarketspicks/mcp
tags: [mcp, finance-payments]
---

# predictionmarketspicks/mcp

> [!info] Small context
> Quant tools for Kalshi and Polymarket (expected value, Kelly sizing, Bayesian updating, odds conversion) plus an NFL fantasy draft assistant.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [predictionmarketspicks/mcp](https://github.com/predictionmarketspicks/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Quant tools for Kalshi and Polymarket (expected value, Kelly sizing, Bayesian updating, odds conversion) plus an NFL fantasy draft assistant.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "predictionmarketspicks - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
