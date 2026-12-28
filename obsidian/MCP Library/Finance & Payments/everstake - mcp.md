---
type: mcp
category: Finance & Payments
name: everstake/mcp
repo: everstake/mcp
official: true
source: https://github.com/everstake/mcp
tags: [mcp, finance-payments]
---

# everstake/mcp

> [!info] Small context
> Everstake non-custodial staking data across many networks: live APY, uptime metrics, rewards calculator, integrations, security and compliance info.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [everstake/mcp](https://github.com/everstake/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Everstake non-custodial staking data across many networks: live APY, uptime metrics, rewards calculator, integrations, security and compliance info.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "everstake - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
