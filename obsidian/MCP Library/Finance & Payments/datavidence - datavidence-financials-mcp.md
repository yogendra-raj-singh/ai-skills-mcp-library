---
type: mcp
category: Finance & Payments
name: datavidence/datavidence-financials-mcp
repo: datavidence/datavidence-financials-mcp
official: true
source: https://github.com/datavidence/datavidence-financials-mcp
tags: [mcp, finance-payments]
---

# datavidence/datavidence-financials-mcp

> [!info] Small context
> Normalized US-GAAP statements for every SEC XBRL filer: point-in-time (as-originally-reported) figures, restatement history and EDGAR source links.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [datavidence/datavidence-financials-mcp](https://github.com/datavidence/datavidence-financials-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Normalized US-GAAP statements for every SEC XBRL filer: point-in-time (as-originally-reported) figures, restatement history and EDGAR source links.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "datavidence - datavidence-financials-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
