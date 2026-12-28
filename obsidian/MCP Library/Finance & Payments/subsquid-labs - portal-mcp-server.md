---
type: mcp
category: Finance & Payments
name: subsquid-labs/portal-mcp-server
repo: subsquid-labs/portal-mcp-server
official: true
source: https://github.com/subsquid-labs/portal-mcp-server
tags: [mcp, finance-payments]
---

# subsquid-labs/portal-mcp-server

> [!info] Small context
> Query onchain data across EVM, Solana, Bitcoin, Substrate and Hyperliquid via the SQD Portal API.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [subsquid-labs/portal-mcp-server](https://github.com/subsquid-labs/portal-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Query onchain data across EVM, Solana, Bitcoin, Substrate and Hyperliquid via the SQD Portal API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "subsquid-labs - portal-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
