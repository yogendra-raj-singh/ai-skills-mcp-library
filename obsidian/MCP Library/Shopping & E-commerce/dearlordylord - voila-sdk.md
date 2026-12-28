---
type: mcp
category: Shopping & E-commerce
name: dearlordylord/voila-sdk
repo: dearlordylord/voila-sdk
official: false
source: https://github.com/dearlordylord/voila-sdk
tags: [mcp, shopping-e-commerce]
---

# dearlordylord/voila-sdk

> [!info] Small context
> Personal Voila grocery automation: search products, check discounts, list delivery slots, read cart and order history and update cart quantities.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [dearlordylord/voila-sdk](https://github.com/dearlordylord/voila-sdk)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Personal Voila grocery automation: search products, check discounts, list delivery slots, read cart and order history and update cart quantities.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dearlordylord - voila-sdk": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
