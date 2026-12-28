---
type: mcp
category: Food & Lifestyle
name: NasserAlbusaidi/macrofactor-mcp
repo: NasserAlbusaidi/macrofactor-mcp
official: false
source: https://github.com/NasserAlbusaidi/macrofactor-mcp
tags: [mcp, food-lifestyle]
---

# NasserAlbusaidi/macrofactor-mcp

> [!info] Small context
> Combines MacroFactor nutrition data with Garmin training data for recovery checks, daily briefings, weekly reports and nutrition-performance correlations.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [NasserAlbusaidi/macrofactor-mcp](https://github.com/NasserAlbusaidi/macrofactor-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Combines MacroFactor nutrition data with Garmin training data for recovery checks, daily briefings, weekly reports and nutrition-performance correlations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nasseralbusaidi - macrofactor-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
