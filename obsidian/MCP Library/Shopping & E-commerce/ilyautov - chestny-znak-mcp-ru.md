---
type: mcp
category: Shopping & E-commerce
name: ilyautov/chestny-znak-mcp-ru
repo: ilyautov/chestny-znak-mcp-ru
official: false
source: https://github.com/ilyautov/chestny-znak-mcp-ru
tags: [mcp, shopping-e-commerce]
---

# ilyautov/chestny-znak-mcp-ru

> [!info] Small context
> Chestny ZNAK (Russian mandatory product marking, GIS MT and SUZ) API: marking codes, emission orders, circulation documents and code checks.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [ilyautov/chestny-znak-mcp-ru](https://github.com/ilyautov/chestny-znak-mcp-ru)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Chestny ZNAK (Russian mandatory product marking, GIS MT and SUZ) API: marking codes, emission orders, circulation documents and code checks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ilyautov - chestny-znak-mcp-ru": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
