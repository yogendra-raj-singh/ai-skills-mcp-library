---
type: mcp
category: Health & Fitness
name: krmisystems/fantasy-football-manager
repo: krmisystems/fantasy-football-manager
official: false
source: https://github.com/krmisystems/fantasy-football-manager
tags: [mcp, health-fitness]
---

# krmisystems/fantasy-football-manager

> [!info] Small context
> ESPN fantasy football tools: draft simulations, lineup recommendations and browser actions within configurable user limits.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [krmisystems/fantasy-football-manager](https://github.com/krmisystems/fantasy-football-manager)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
ESPN fantasy football tools: draft simulations, lineup recommendations and browser actions within configurable user limits.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "krmisystems - fantasy-football-manager": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
