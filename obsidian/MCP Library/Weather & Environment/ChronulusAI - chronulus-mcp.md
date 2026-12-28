---
type: mcp
category: Weather & Environment
name: ChronulusAI/chronulus-mcp
repo: ChronulusAI/chronulus-mcp
official: false
source: https://github.com/ChronulusAI/chronulus-mcp
tags: [mcp, weather-environment]
---

# ChronulusAI/chronulus-mcp

> [!info] Small context
> Forecasting and prediction with Chronulus AI agents.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [ChronulusAI/chronulus-mcp](https://github.com/ChronulusAI/chronulus-mcp)
- **Official / reference server:** —
- **Listed under:** Data Science Tools

## What it does
Forecasting and prediction with Chronulus AI agents.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "chronulusai - chronulus-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
