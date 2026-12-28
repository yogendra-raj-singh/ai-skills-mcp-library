---
type: mcp
category: Finance & Payments
name: Trade-Agent/trade-agent-mcp
repo: Trade-Agent/trade-agent-mcp
official: true
source: https://github.com/Trade-Agent/trade-agent-mcp.git
tags: [mcp, finance-payments]
---

# Trade-Agent/trade-agent-mcp

> [!info] Small context
> Trade stocks and crypto on brokerages such as Robinhood, E*Trade, Coinbase and Kraken via Trade Agent.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [Trade-Agent/trade-agent-mcp](https://github.com/Trade-Agent/trade-agent-mcp.git)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Trade stocks and crypto on brokerages such as Robinhood, E*Trade, Coinbase and Kraken via Trade Agent.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "trade-agent - trade-agent-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
