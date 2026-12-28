---
type: mcp
category: Finance & Payments
name: Savvly/savvly-mcp
repo: Savvly/savvly-mcp
official: true
source: https://github.com/Savvly/savvly-mcp
tags: [mcp, finance-payments]
---

# Savvly/savvly-mcp

> [!info] Small context
> Savvly Longevity Benefit Fund: retirement projections (lump-sum, monthly, full trajectory), product comparisons, eligibility checks and FAQ search.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [Savvly/savvly-mcp](https://github.com/Savvly/savvly-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Savvly Longevity Benefit Fund: retirement projections (lump-sum, monthly, full trajectory), product comparisons, eligibility checks and FAQ search.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "savvly - savvly-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
