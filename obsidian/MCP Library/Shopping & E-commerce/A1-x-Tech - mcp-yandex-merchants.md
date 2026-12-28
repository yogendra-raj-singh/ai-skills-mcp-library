---
type: mcp
category: Shopping & E-commerce
name: A1-x-Tech/mcp-yandex-merchants
repo: A1-x-Tech/mcp-yandex-merchants
official: false
source: https://github.com/A1-x-Tech/mcp-yandex-merchants
tags: [mcp, shopping-e-commerce]
---

# A1-x-Tech/mcp-yandex-merchants

> [!info] Small context
> Yandex Merchants API: product feeds, offer prices, discounts and hiding or unhiding offers in Yandex Search.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [A1-x-Tech/mcp-yandex-merchants](https://github.com/A1-x-Tech/mcp-yandex-merchants)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Yandex Merchants API: product feeds, offer prices, discounts and hiding or unhiding offers in Yandex Search.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "a1-x-tech - mcp-yandex-merchants": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
