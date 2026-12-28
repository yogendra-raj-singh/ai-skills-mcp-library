---
type: mcp
category: Food & Lifestyle
name: Dudude-bit/yandex-lavka-mcp
repo: Dudude-bit/yandex-lavka-mcp
official: false
source: https://github.com/Dudude-bit/yandex-lavka-mcp
tags: [mcp, food-lifestyle]
---

# Dudude-bit/yandex-lavka-mcp

> [!info] Small context
> Unofficial Yandex Lavka (Russia) grocery ordering: search the catalog, build a cart and place orders with two-step confirmation before any charge.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [Dudude-bit/yandex-lavka-mcp](https://github.com/Dudude-bit/yandex-lavka-mcp)
- **Official / reference server:** —
- **Listed under:** Delivery

## What it does
Unofficial Yandex Lavka (Russia) grocery ordering: search the catalog, build a cart and place orders with two-step confirmation before any charge.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dudude-bit - yandex-lavka-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
