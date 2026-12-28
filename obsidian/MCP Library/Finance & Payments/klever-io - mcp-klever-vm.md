---
type: mcp
category: Finance & Payments
name: klever-io/mcp-klever-vm
repo: klever-io/mcp-klever-vm
official: true
source: https://github.com/klever-io/mcp-klever-vm
tags: [mcp, finance-payments]
---

# klever-io/mcp-klever-vm

> [!info] Small context
> Klever blockchain smart contract development, on-chain data exploration, account and asset queries, transaction analysis and contract deployment.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [klever-io/mcp-klever-vm](https://github.com/klever-io/mcp-klever-vm)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Klever blockchain smart contract development, on-chain data exploration, account and asset queries, transaction analysis and contract deployment.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "klever-io - mcp-klever-vm": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
