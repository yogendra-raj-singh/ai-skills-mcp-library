---
type: mcp
category: Finance & Payments
name: BananaCrystal/mcp-server-bananacrystal
repo: BananaCrystal/mcp-server-bananacrystal
official: true
source: https://github.com/BananaCrystal/mcp-server-bananacrystal
tags: [mcp, finance-payments]
---

# BananaCrystal/mcp-server-bananacrystal

> [!info] Small context
> Give your AI agent a wallet: live FX rates, swaps and payments in 140+ local currencies.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [BananaCrystal/mcp-server-bananacrystal](https://github.com/BananaCrystal/mcp-server-bananacrystal)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Give your AI agent a wallet: live FX rates, swaps and payments in 140+ local currencies.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bananacrystal - mcp-server-bananacrystal": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
