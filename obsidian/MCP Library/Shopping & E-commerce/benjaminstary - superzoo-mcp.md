---
type: mcp
category: Shopping & E-commerce
name: benjaminstary/superzoo-mcp
repo: benjaminstary/superzoo-mcp
official: false
source: https://github.com/benjaminstary/superzoo-mcp
tags: [mcp, shopping-e-commerce]
---

# benjaminstary/superzoo-mcp

> [!info] Small context
> Read-only pet supply search, price lookup, and store availability across Super zoo storefronts in Slovakia, Czechia, and Poland.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [benjaminstary/superzoo-mcp](https://github.com/benjaminstary/superzoo-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Read-only pet supply search, price lookup, and store availability across Super zoo storefronts in Slovakia, Czechia, and Poland.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "benjaminstary - superzoo-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
