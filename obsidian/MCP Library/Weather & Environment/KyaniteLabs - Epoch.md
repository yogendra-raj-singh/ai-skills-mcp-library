---
type: mcp
category: Weather & Environment
name: KyaniteLabs/Epoch
repo: KyaniteLabs/Epoch
official: false
source: https://github.com/KyaniteLabs/Epoch
tags: [mcp, weather-environment]
---

# KyaniteLabs/Epoch

> [!info] Small context
> Software estimation: PERT, COCOMO II, Monte Carlo, sprint forecasting, token-to-time and cost mapping, and schedule-risk analysis.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [KyaniteLabs/Epoch](https://github.com/KyaniteLabs/Epoch)
- **Official / reference server:** —
- **Listed under:** Product Management

## What it does
Software estimation: PERT, COCOMO II, Monte Carlo, sprint forecasting, token-to-time and cost mapping, and schedule-risk analysis.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kyanitelabs - epoch": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
