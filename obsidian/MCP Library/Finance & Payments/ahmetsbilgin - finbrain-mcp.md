---
type: mcp
category: Finance & Payments
name: ahmetsbilgin/finbrain-mcp
repo: ahmetsbilgin/finbrain-mcp
official: true
source: https://github.com/ahmetsbilgin/finbrain-mcp
tags: [mcp, finance-payments]
---

# ahmetsbilgin/finbrain-mcp

> [!info] Small context
> Alternative financial data from FinBrain.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [ahmetsbilgin/finbrain-mcp](https://github.com/ahmetsbilgin/finbrain-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Alternative financial data from FinBrain.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ahmetsbilgin - finbrain-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
