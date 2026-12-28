---
type: mcp
category: Food & Lifestyle
name: icyberdeveloper/tbank-mcp
repo: icyberdeveloper/tbank-mcp
official: false
source: https://github.com/icyberdeveloper/tbank-mcp
tags: [mcp, food-lifestyle]
---

# icyberdeveloper/tbank-mcp

> [!info] Small context
> T-Bank mobile banking: accounts, cards, transfers, bill pay, grocery ordering, tickets and travel search.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [icyberdeveloper/tbank-mcp](https://github.com/icyberdeveloper/tbank-mcp)
- **Official / reference server:** —
- **Listed under:** Finance & Fintech

## What it does
T-Bank mobile banking: accounts, cards, transfers, bill pay, grocery ordering, tickets and travel search.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "icyberdeveloper - tbank-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
