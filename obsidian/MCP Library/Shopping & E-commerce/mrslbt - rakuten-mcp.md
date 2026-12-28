---
type: mcp
category: Shopping & E-commerce
name: mrslbt/rakuten-mcp
repo: mrslbt/rakuten-mcp
official: false
source: https://github.com/mrslbt/rakuten-mcp
tags: [mcp, shopping-e-commerce]
---

# mrslbt/rakuten-mcp

> [!info] Small context
> Rakuten API integration for Japan: product search, hotel and travel booking, and recipe lookup.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [mrslbt/rakuten-mcp](https://github.com/mrslbt/rakuten-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Rakuten API integration for Japan: product search, hotel and travel booking, and recipe lookup.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mrslbt - rakuten-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
