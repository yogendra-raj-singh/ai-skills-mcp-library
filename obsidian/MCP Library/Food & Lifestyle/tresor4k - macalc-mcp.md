---
type: mcp
category: Food & Lifestyle
name: tresor4k/macalc-mcp
repo: tresor4k/macalc-mcp
official: false
source: https://github.com/tresor4k/macalc-mcp
tags: [mcp, food-lifestyle]
---

# tresor4k/macalc-mcp

> [!info] Small context
> Everyday calculators for finance, tax (eight countries), health, math, science, construction, conversions, education, sport, cooking and travel.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [tresor4k/macalc-mcp](https://github.com/tresor4k/macalc-mcp)
- **Official / reference server:** —
- **Listed under:** Finance & Fintech

## What it does
Everyday calculators for finance, tax (eight countries), health, math, science, construction, conversions, education, sport, cooking and travel.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tresor4k - macalc-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
