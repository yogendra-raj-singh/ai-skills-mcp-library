---
type: mcp
category: Shopping & E-commerce
name: HasData/amazon-mcp
repo: HasData/amazon-mcp
official: false
source: https://github.com/HasData/amazon-mcp
tags: [mcp, shopping-e-commerce]
---

# HasData/amazon-mcp

> [!info] Small context
> Amazon data as JSON: keyword search, product details by ASIN, reviews, seller profiles and seller catalogs across marketplaces.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [HasData/amazon-mcp](https://github.com/HasData/amazon-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Amazon data as JSON: keyword search, product details by ASIN, reviews, seller profiles and seller catalogs across marketplaces.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hasdata - amazon-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
