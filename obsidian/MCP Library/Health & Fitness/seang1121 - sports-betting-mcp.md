---
type: mcp
category: Health & Fitness
name: seang1121/sports-betting-mcp
repo: seang1121/sports-betting-mcp
official: false
source: https://github.com/seang1121/sports-betting-mcp
tags: [mcp, health-fitness]
---

# seang1121/sports-betting-mcp

> [!info] Small context
> Sports betting picks, odds, injuries and line movement for NBA, NHL, NCAAB and MLB, with visual bet slip cards showing edges.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [seang1121/sports-betting-mcp](https://github.com/seang1121/sports-betting-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Sports betting picks, odds, injuries and line movement for NBA, NHL, NCAAB and MLB, with visual bet slip cards showing edges.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "seang1121 - sports-betting-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
