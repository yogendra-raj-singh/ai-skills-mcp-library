---
type: mcp
category: Health & Fitness
name: partymola/fitbit-mcp
repo: partymola/fitbit-mcp
official: false
source: https://github.com/partymola/fitbit-mcp
tags: [mcp, health-fitness]
---

# partymola/fitbit-mcp

> [!info] Small context
> Fitbit Web API access with a local SQLite cache and trend analysis for heart rate, activity, exercises, sleep, weight, SpO2 and HRV.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [partymola/fitbit-mcp](https://github.com/partymola/fitbit-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Fitbit Web API access with a local SQLite cache and trend analysis for heart rate, activity, exercises, sleep, weight, SpO2 and HRV.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "partymola - fitbit-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
