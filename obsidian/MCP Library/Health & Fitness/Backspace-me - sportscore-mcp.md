---
type: mcp
category: Health & Fitness
name: Backspace-me/sportscore-mcp
repo: Backspace-me/sportscore-mcp
official: false
source: https://github.com/Backspace-me/sportscore-mcp
tags: [mcp, health-fitness]
---

# Backspace-me/sportscore-mcp

> [!info] Small context
> Live scores, standings, top scorers, player stats and knockout brackets for football, basketball, cricket and tennis.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [Backspace-me/sportscore-mcp](https://github.com/Backspace-me/sportscore-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Live scores, standings, top scorers, player stats and knockout brackets for football, basketball, cricket and tennis.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "backspace-me - sportscore-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
