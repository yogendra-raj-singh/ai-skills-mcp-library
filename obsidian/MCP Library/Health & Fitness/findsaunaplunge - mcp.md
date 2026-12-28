---
type: mcp
category: Health & Fitness
name: findsaunaplunge/mcp
repo: findsaunaplunge/mcp
official: true
source: https://github.com/findsaunaplunge/mcp
tags: [mcp, health-fitness]
---

# findsaunaplunge/mcp

> [!info] Small context
> Cold plunge, sauna and contrast-therapy venues across US metros, with dated temperatures and prices from each venue's own pages, plus city stats.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [findsaunaplunge/mcp](https://github.com/findsaunaplunge/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Health & Wellness

## What it does
Cold plunge, sauna and contrast-therapy venues across US metros, with dated temperatures and prices from each venue's own pages, plus city stats.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "findsaunaplunge - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
