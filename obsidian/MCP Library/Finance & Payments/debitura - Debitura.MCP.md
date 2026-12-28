---
type: mcp
category: Finance & Payments
name: debitura/Debitura.MCP
repo: debitura/Debitura.MCP
official: true
source: https://github.com/debitura/Debitura.MCP
tags: [mcp, finance-payments]
---

# debitura/Debitura.MCP

> [!info] Small context
> Cross-border debt collection with Debitura: submit cases to local partners, check case status, read partner messages and get quotes.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [debitura/Debitura.MCP](https://github.com/debitura/Debitura.MCP)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Cross-border debt collection with Debitura: submit cases to local partners, check case status, read partner messages and get quotes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "debitura - debitura.mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
