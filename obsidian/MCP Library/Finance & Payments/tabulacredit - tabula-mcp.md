---
type: mcp
category: Finance & Payments
name: tabulacredit/tabula-mcp
repo: tabulacredit/tabula-mcp
official: true
source: https://github.com/tabulacredit/tabula-mcp
tags: [mcp, finance-payments]
---

# tabulacredit/tabula-mcp

> [!info] Small context
> Credit for AI agents on Robinhood Chain and Base: pay x402 sellers on credit, repay with one signature and no ETH.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [tabulacredit/tabula-mcp](https://github.com/tabulacredit/tabula-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Credit for AI agents on Robinhood Chain and Base: pay x402 sellers on credit, repay with one signature and no ETH.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tabulacredit - tabula-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
