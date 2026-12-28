---
type: mcp
category: Shopping & E-commerce
name: ncosic/webotee-mcp
repo: ncosic/webotee-mcp
official: false
source: https://github.com/ncosic/webotee-mcp
tags: [mcp, shopping-e-commerce]
---

# ncosic/webotee-mcp

> [!info] Small context
> Read-only Amazon market intelligence from Webotee: brands, sellers, ASINs, under-competed niches, buy-box history and Amazon/Walmart overlap.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [ncosic/webotee-mcp](https://github.com/ncosic/webotee-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Read-only Amazon market intelligence from Webotee: brands, sellers, ASINs, under-competed niches, buy-box history and Amazon/Walmart overlap.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ncosic - webotee-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
