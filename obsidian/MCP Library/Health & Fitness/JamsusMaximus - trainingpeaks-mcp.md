---
type: mcp
category: Health & Fitness
name: JamsusMaximus/trainingpeaks-mcp
repo: JamsusMaximus/trainingpeaks-mcp
official: false
source: https://github.com/JamsusMaximus/trainingpeaks-mcp
tags: [mcp, health-fitness]
---

# JamsusMaximus/trainingpeaks-mcp

> [!info] Small context
> Query TrainingPeaks workouts, analyze CTL/ATL/TSB fitness metrics and compare power and pace PRs.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [JamsusMaximus/trainingpeaks-mcp](https://github.com/JamsusMaximus/trainingpeaks-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Query TrainingPeaks workouts, analyze CTL/ATL/TSB fitness metrics and compare power and pace PRs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jamsusmaximus - trainingpeaks-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
