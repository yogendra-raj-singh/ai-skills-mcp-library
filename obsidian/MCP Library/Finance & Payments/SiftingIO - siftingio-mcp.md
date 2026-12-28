---
type: mcp
category: Finance & Payments
name: SiftingIO/siftingio-mcp
repo: SiftingIO/siftingio-mcp
official: true
source: https://github.com/SiftingIO/siftingio-mcp
tags: [mcp, finance-payments]
---

# SiftingIO/siftingio-mcp

> [!info] Small context
> Live and historical data for stocks, forex, crypto, commodities and DEXs, plus fundamentals, filings and market calendars.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [SiftingIO/siftingio-mcp](https://github.com/SiftingIO/siftingio-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Live and historical data for stocks, forex, crypto, commodities and DEXs, plus fundamentals, filings and market calendars.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "siftingio - siftingio-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
