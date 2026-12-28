---
type: mcp
category: Food & Lifestyle
name: mgnirck/lecka-mcp
repo: mgnirck/lecka-mcp
official: false
source: https://github.com/mgnirck/lecka-mcp
tags: [mcp, food-lifestyle]
---

# mgnirck/lecka-mcp

> [!info] Small context
> Race nutrition planning for endurance athletes: carb, sodium and fluid targets plus Lecka product recommendations by race type, conditions and weight.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [mgnirck/lecka-mcp](https://github.com/mgnirck/lecka-mcp)
- **Official / reference server:** —
- **Listed under:** Biology, Medicine and Bioinformatics

## What it does
Race nutrition planning for endurance athletes: carb, sodium and fluid targets plus Lecka product recommendations by race type, conditions and weight.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mgnirck - lecka-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
