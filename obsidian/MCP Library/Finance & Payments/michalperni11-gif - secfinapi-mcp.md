---
type: mcp
category: Finance & Payments
name: michalperni11-gif/secfinapi-mcp
repo: michalperni11-gif/secfinapi-mcp
official: true
source: https://github.com/michalperni11-gif/secfinapi-mcp
tags: [mcp, finance-payments]
---

# michalperni11-gif/secfinapi-mcp

> [!info] Small context
> Standardized SEC EDGAR financial data for US public companies: income statements, balance sheets, cash flow and ratios, normalized from XBRL.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [michalperni11-gif/secfinapi-mcp](https://github.com/michalperni11-gif/secfinapi-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Standardized SEC EDGAR financial data for US public companies: income statements, balance sheets, cash flow and ratios, normalized from XBRL.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "michalperni11-gif - secfinapi-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
