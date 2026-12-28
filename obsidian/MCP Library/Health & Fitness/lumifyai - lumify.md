---
type: mcp
category: Health & Fitness
name: lumifyai/lumify
repo: lumifyai/lumify
official: false
source: https://github.com/lumifyai/lumify
tags: [mcp, health-fitness]
---

# lumifyai/lumify

> [!info] Small context
> Sports intelligence: schedules, live scores, odds, betting splits and explainable bet confidence.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [lumifyai/lumify](https://github.com/lumifyai/lumify)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Sports intelligence: schedules, live scores, odds, betting splits and explainable bet confidence.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lumifyai - lumify": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
