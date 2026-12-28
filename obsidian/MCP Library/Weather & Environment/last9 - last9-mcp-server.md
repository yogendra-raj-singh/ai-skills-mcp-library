---
type: mcp
category: Weather & Environment
name: last9/last9-mcp-server
repo: last9/last9-mcp-server
official: false
source: https://github.com/last9/last9-mcp-server
tags: [mcp, weather-environment]
---

# last9/last9-mcp-server

> [!info] Small context
> Bring real-time production logs, metrics and traces from Last9 into your local environment to fix code.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [last9/last9-mcp-server](https://github.com/last9/last9-mcp-server)
- **Official / reference server:** —
- **Listed under:** Monitoring

## What it does
Bring real-time production logs, metrics and traces from Last9 into your local environment to fix code.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "last9 - last9-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
