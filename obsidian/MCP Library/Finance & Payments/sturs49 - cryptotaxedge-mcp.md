---
type: mcp
category: Finance & Payments
name: sturs49/cryptotaxedge-mcp
repo: sturs49/cryptotaxedge-mcp
official: true
source: https://github.com/sturs49/cryptotaxedge-mcp
tags: [mcp, finance-payments]
---

# sturs49/cryptotaxedge-mcp

> [!info] Small context
> US tax classification for on-chain transactions: submit a transaction hash to get its category, tax treatment, a confidence score and a review flag.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [sturs49/cryptotaxedge-mcp](https://github.com/sturs49/cryptotaxedge-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
US tax classification for on-chain transactions: submit a transaction hash to get its category, tax treatment, a confidence score and a review flag.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sturs49 - cryptotaxedge-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
