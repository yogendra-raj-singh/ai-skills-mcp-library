---
type: mcp
category: Food & Lifestyle
name: ericblair1903/nutrients-mcp
repo: ericblair1903/nutrients-mcp
official: false
source: https://github.com/ericblair1903/nutrients-mcp
tags: [mcp, food-lifestyle]
---

# ericblair1903/nutrients-mcp

> [!info] Small context
> Nutrition analysis from a food photo or text description: calories, macros, vitamins, minerals, allergens and dietary flags.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [ericblair1903/nutrients-mcp](https://github.com/ericblair1903/nutrients-mcp)
- **Official / reference server:** —
- **Listed under:** Biology, Medicine and Bioinformatics

## What it does
Nutrition analysis from a food photo or text description: calories, macros, vitamins, minerals, allergens and dietary flags.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ericblair1903 - nutrients-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
