---
type: mcp
category: Health & Fitness
name: jordanlyall/wc26-mcp
repo: jordanlyall/wc26-mcp
official: false
source: https://github.com/jordanlyall/wc26-mcp
tags: [mcp, health-fitness]
---

# jordanlyall/wc26-mcp

> [!info] Small context
> FIFA World Cup 2026 data: matches, teams, venues, city guides, fan zones, visa requirements, injuries, odds and standings.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [jordanlyall/wc26-mcp](https://github.com/jordanlyall/wc26-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
FIFA World Cup 2026 data: matches, teams, venues, city guides, fan zones, visa requirements, injuries, odds and standings.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jordanlyall - wc26-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
