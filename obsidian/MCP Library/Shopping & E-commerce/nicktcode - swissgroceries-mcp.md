---
type: mcp
category: Shopping & E-commerce
name: nicktcode/swissgroceries-mcp
repo: nicktcode/swissgroceries-mcp
official: false
source: https://github.com/nicktcode/swissgroceries-mcp
tags: [mcp, shopping-e-commerce]
---

# nicktcode/swissgroceries-mcp

> [!info] Small context
> Swiss grocery search, weekly promotions and multi-store shopping plans across Migros, Coop, Aldi, Denner, Lidl and more, with unit-price comparison.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [nicktcode/swissgroceries-mcp](https://github.com/nicktcode/swissgroceries-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Swiss grocery search, weekly promotions and multi-store shopping plans across Migros, Coop, Aldi, Denner, Lidl and more, with unit-price comparison.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nicktcode - swissgroceries-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
