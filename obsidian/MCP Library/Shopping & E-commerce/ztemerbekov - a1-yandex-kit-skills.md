---
type: mcp
category: Shopping & E-commerce
name: ztemerbekov/a1-yandex-kit-skills
repo: ztemerbekov/a1-yandex-kit-skills
official: false
source: https://github.com/ztemerbekov/a1-yandex-kit-skills
tags: [mcp, shopping-e-commerce]
---

# ztemerbekov/a1-yandex-kit-skills

> [!info] Small context
> Yandex KIT e-commerce platform: manage products and variants, prices, orders, discounts, promo codes, collections, warehouses and webhooks.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [ztemerbekov/a1-yandex-kit-skills](https://github.com/ztemerbekov/a1-yandex-kit-skills)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Yandex KIT e-commerce platform: manage products and variants, prices, orders, discounts, promo codes, collections, warehouses and webhooks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ztemerbekov - a1-yandex-kit-skills": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
