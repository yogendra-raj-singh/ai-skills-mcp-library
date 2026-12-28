---
type: mcp
category: Finance & Payments
name: getAlby/mcp
repo: getAlby/mcp
official: true
source: https://github.com/getAlby/mcp
tags: [mcp, finance-payments]
---

# getAlby/mcp

> [!info] Small context
> Connect any Bitcoin Lightning wallet to send and receive instant payments.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [getAlby/mcp](https://github.com/getAlby/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Connect any Bitcoin Lightning wallet to send and receive instant payments.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "getalby - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
