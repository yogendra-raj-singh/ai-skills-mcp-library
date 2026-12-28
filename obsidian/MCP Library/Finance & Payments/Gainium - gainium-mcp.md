---
type: mcp
category: Finance & Payments
name: Gainium/gainium-mcp
repo: Gainium/gainium-mcp
official: true
source: https://github.com/Gainium/gainium-mcp
tags: [mcp, finance-payments]
---

# Gainium/gainium-mcp

> [!info] Small context
> Manage Gainium DCA, Combo and Grid trading bots: bots, deals, balances, backtests, the crypto screener and strategy presets.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [Gainium/gainium-mcp](https://github.com/Gainium/gainium-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Manage Gainium DCA, Combo and Grid trading bots: bots, deals, balances, backtests, the crypto screener and strategy presets.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gainium - gainium-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
