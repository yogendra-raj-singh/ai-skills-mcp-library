---
type: mcp
category: Finance & Payments
name: ahnlabio/bicscan-mcp
repo: ahnlabio/bicscan-mcp
official: true
source: https://github.com/ahnlabio/bicscan-mcp
tags: [mcp, finance-payments]
---

# ahnlabio/bicscan-mcp

> [!info] Small context
> BICScan risk scores and asset holdings for EVM addresses (EOA, CA, ENS) and domain names.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [ahnlabio/bicscan-mcp](https://github.com/ahnlabio/bicscan-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
BICScan risk scores and asset holdings for EVM addresses (EOA, CA, ENS) and domain names.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ahnlabio - bicscan-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
