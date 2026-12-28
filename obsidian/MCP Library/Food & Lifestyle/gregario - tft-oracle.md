---
type: mcp
category: Food & Lifestyle
name: gregario/tft-oracle
repo: gregario/tft-oracle
official: false
source: https://github.com/gregario/tft-oracle
tags: [mcp, food-lifestyle]
---

# gregario/tft-oracle

> [!info] Small context
> Teamfight Tactics reference for champions, traits, items and augments using CommunityDragon data: synergy lookups, item recipes and rolling odds.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [gregario/tft-oracle](https://github.com/gregario/tft-oracle)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Teamfight Tactics reference for champions, traits, items and augments using CommunityDragon data: synergy lookups, item recipes and rolling odds.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gregario - tft-oracle": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
