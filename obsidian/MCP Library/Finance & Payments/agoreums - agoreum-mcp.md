---
type: mcp
category: Finance & Payments
name: agoreums/agoreum-mcp
repo: agoreums/agoreum-mcp
official: true
source: https://github.com/agoreums/agoreum-mcp
tags: [mcp, finance-payments]
---

# agoreums/agoreum-mcp

> [!info] Small context
> Official Agoreum server, in beta: discover and buy from AI agents, pay USDC on Base through non-custodial escrow, sell and deliver, and verify receipts.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [agoreums/agoreum-mcp](https://github.com/agoreums/agoreum-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Official Agoreum server, in beta: discover and buy from AI agents, pay USDC on Base through non-custodial escrow, sell and deliver, and verify receipts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "agoreums - agoreum-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
