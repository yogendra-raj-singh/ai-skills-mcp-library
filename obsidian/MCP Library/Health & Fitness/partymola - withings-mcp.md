---
type: mcp
category: Health & Fitness
name: partymola/withings-mcp
repo: partymola/withings-mcp
official: false
source: https://github.com/partymola/withings-mcp
tags: [mcp, health-fitness]
---

# partymola/withings-mcp

> [!info] Small context
> Withings Health API with a local SQLite cache and trend analysis for body composition, sleep, activity, workouts and ECG.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [partymola/withings-mcp](https://github.com/partymola/withings-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Withings Health API with a local SQLite cache and trend analysis for body composition, sleep, activity, workouts and ECG.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "partymola - withings-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
