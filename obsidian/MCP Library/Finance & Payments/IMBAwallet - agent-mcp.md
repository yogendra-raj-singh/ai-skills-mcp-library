---
type: mcp
category: Finance & Payments
name: IMBAwallet/agent-mcp
repo: IMBAwallet/agent-mcp
official: true
source: https://github.com/IMBAwallet/agent-mcp
tags: [mcp, finance-payments]
---

# IMBAwallet/agent-mcp

> [!info] Small context
> IMBA Wallet for agents: docs, plus USDT TRC-20 deposits and spending on prepaid Visa cards, travel eSIMs and gift cards. No withdrawals.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [IMBAwallet/agent-mcp](https://github.com/IMBAwallet/agent-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
IMBA Wallet for agents: docs, plus USDT TRC-20 deposits and spending on prepaid Visa cards, travel eSIMs and gift cards. No withdrawals.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "imbawallet - agent-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
