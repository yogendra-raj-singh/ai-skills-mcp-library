---
type: mcp
category: Finance & Payments
name: OilpriceAPI/mcp-server
repo: OilpriceAPI/mcp-server
official: true
source: https://github.com/OilpriceAPI/mcp-server
tags: [mcp, finance-payments]
---

# OilpriceAPI/mcp-server

> [!info] Small context
> Real-time oil, gas and commodity prices: spot, history, futures curves, price alerts and market briefs for Brent, WTI, diesel, jet fuel and more.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [OilpriceAPI/mcp-server](https://github.com/OilpriceAPI/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Real-time oil, gas and commodity prices: spot, history, futures curves, price alerts and market briefs for Brent, WTI, diesel, jet fuel and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "oilpriceapi - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
