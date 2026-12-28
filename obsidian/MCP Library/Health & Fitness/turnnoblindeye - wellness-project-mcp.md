---
type: mcp
category: Health & Fitness
name: turnnoblindeye/wellness-project-mcp
repo: turnnoblindeye/wellness-project-mcp
official: true
source: https://github.com/turnnoblindeye/wellness-project-mcp
tags: [mcp, health-fitness]
---

# turnnoblindeye/wellness-project-mcp

> [!info] Small context
> Read workouts, sleep, nutrition and recovery data from Apple Health, Fitbit, Oura and Google Health Connect, with inline chart widgets.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [turnnoblindeye/wellness-project-mcp](https://github.com/turnnoblindeye/wellness-project-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Sports

## What it does
Read workouts, sleep, nutrition and recovery data from Apple Health, Fitbit, Oura and Google Health Connect, with inline chart widgets.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "turnnoblindeye - wellness-project-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
