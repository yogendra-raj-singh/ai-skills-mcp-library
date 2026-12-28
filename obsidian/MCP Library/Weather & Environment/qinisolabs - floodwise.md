---
type: mcp
category: Weather & Environment
name: qinisolabs/floodwise
repo: qinisolabs/floodwise
official: false
source: https://github.com/qinisolabs/floodwise
tags: [mcp, weather-environment]
---

# qinisolabs/floodwise

> [!info] Small context
> Long-term flood-risk bands for England by postcode from Environment Agency open data.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [qinisolabs/floodwise](https://github.com/qinisolabs/floodwise)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Long-term flood-risk bands for England by postcode from Environment Agency open data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "qinisolabs - floodwise": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
