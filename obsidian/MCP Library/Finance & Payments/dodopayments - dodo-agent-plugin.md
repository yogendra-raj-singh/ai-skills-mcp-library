---
type: mcp
category: Finance & Payments
name: dodopayments/dodo-agent-plugin
repo: dodopayments/dodo-agent-plugin
official: true
source: https://github.com/dodopayments/dodo-agent-plugin
tags: [mcp, finance-payments]
---

# dodopayments/dodo-agent-plugin

> [!info] Small context
> Dodo Payments: manage payments, subscriptions, customers, products, refunds, license keys and usage-based billing, plus semantic search over the docs.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [dodopayments/dodo-agent-plugin](https://github.com/dodopayments/dodo-agent-plugin)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Dodo Payments: manage payments, subscriptions, customers, products, refunds, license keys and usage-based billing, plus semantic search over the docs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dodopayments - dodo-agent-plugin": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
