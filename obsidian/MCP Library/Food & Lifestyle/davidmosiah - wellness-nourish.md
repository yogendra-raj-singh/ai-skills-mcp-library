---
type: mcp
category: Food & Lifestyle
name: davidmosiah/wellness-nourish
repo: davidmosiah/wellness-nourish
official: false
source: https://github.com/davidmosiah/wellness-nourish
tags: [mcp, food-lifestyle]
---

# davidmosiah/wellness-nourish

> [!info] Small context
> Nutrition and hydration tracking: food search, barcode lookup, meal estimation, intake logs and daily summaries.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [davidmosiah/wellness-nourish](https://github.com/davidmosiah/wellness-nourish)
- **Official / reference server:** —
- **Listed under:** Biology, Medicine and Bioinformatics

## What it does
Nutrition and hydration tracking: food search, barcode lookup, meal estimation, intake logs and daily summaries.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "davidmosiah - wellness-nourish": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
