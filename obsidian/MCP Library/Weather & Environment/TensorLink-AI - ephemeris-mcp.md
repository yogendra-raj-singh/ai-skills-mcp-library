---
type: mcp
category: Weather & Environment
name: TensorLink-AI/ephemeris-mcp
repo: TensorLink-AI/ephemeris-mcp
official: true
source: https://github.com/TensorLink-AI/ephemeris-mcp
tags: [mcp, weather-environment]
---

# TensorLink-AI/ephemeris-mcp

> [!info] Small context
> Probabilistic time-series forecasting: quantile forecasts from Chronos-2, TimesFM 2.5, Toto 2, TiRex-2 and IBM Granite foundation models, routed to one model, named explicitly, or ensembled. Remote server with an npm stdio bridge.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [TensorLink-AI/ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Science Tools

## What it does
Probabilistic time-series forecasting: quantile forecasts from Chronos-2, TimesFM 2.5, Toto 2, TiRex-2 and IBM Granite foundation models, routed to one model, named explicitly, or ensembled. Remote server with an npm stdio bridge.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tensorlink-ai - ephemeris-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
