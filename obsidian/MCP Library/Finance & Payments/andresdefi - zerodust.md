---
type: mcp
category: Finance & Payments
name: andresdefi/zerodust
repo: andresdefi/zerodust
official: true
source: https://github.com/andresdefi/zerodust
tags: [mcp, finance-payments]
---

# andresdefi/zerodust

> [!info] Small context
> Sweep native gas balances to exactly zero on EVM chains via EIP-7702 sponsored execution, same-chain or cross-chain, to allowlisted destinations.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [andresdefi/zerodust](https://github.com/andresdefi/zerodust)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Sweep native gas balances to exactly zero on EVM chains via EIP-7702 sponsored execution, same-chain or cross-chain, to allowlisted destinations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "andresdefi - zerodust": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
