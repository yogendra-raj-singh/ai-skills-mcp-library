---
type: mcp
category: Health & Fitness
name: googlarz/suunto-mcp
repo: googlarz/suunto-mcp
official: false
source: https://github.com/googlarz/suunto-mcp
tags: [mcp, health-fitness]
---

# googlarz/suunto-mcp

> [!info] Small context
> Suunto watch data via the Suunto API: workouts, time-series samples, FIT decoding, GPX export, 24/7 activity, sleep and recovery/HRV.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [googlarz/suunto-mcp](https://github.com/googlarz/suunto-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Suunto watch data via the Suunto API: workouts, time-series samples, FIT decoding, GPX export, 24/7 activity, sleep and recovery/HRV.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "googlarz - suunto-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
