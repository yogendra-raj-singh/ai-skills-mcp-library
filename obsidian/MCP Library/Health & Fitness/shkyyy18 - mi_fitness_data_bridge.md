---
type: mcp
category: Health & Fitness
name: shkyyy18/mi_fitness_data_bridge
repo: shkyyy18/mi_fitness_data_bridge
official: false
source: https://github.com/shkyyy18/mi_fitness_data_bridge
tags: [mcp, health-fitness]
---

# shkyyy18/mi_fitness_data_bridge

> [!info] Small context
> Unofficial Mi Fitness connector: local SQLite storage and JSON/CSV exports of sleep, activity, workouts and other records.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [shkyyy18/mi_fitness_data_bridge](https://github.com/shkyyy18/mi_fitness_data_bridge)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Unofficial Mi Fitness connector: local SQLite storage and JSON/CSV exports of sleep, activity, workouts and other records.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "shkyyy18 - mi_fitness_data_bridge": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
