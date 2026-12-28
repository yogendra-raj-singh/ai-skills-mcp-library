---
type: mcp
category: Health & Fitness
name: persistmcp/aim
repo: persistmcp/aim
official: false
source: https://github.com/persistmcp/aim
tags: [mcp, health-fitness]
---

# persistmcp/aim

> [!info] Small context
> Workout memory: logs sets, weights, estimated 1RM, per-muscle volume and recovery so the next session is planned from your training history.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [persistmcp/aim](https://github.com/persistmcp/aim)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Workout memory: logs sets, weights, estimated 1RM, per-muscle volume and recovery so the next session is planned from your training history.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "persistmcp - aim": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
