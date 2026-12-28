---
type: mcp
category: Weather & Environment
name: jagan-shanmugam/climatiq-mcp-server
repo: jagan-shanmugam/climatiq-mcp-server
official: false
source: https://github.com/jagan-shanmugam/climatiq-mcp-server
tags: [mcp, weather-environment]
---

# jagan-shanmugam/climatiq-mcp-server

> [!info] Small context
> Calculate carbon emissions and climate impact via the Climatiq API.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [jagan-shanmugam/climatiq-mcp-server](https://github.com/jagan-shanmugam/climatiq-mcp-server)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Calculate carbon emissions and climate impact via the Climatiq API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jagan-shanmugam - climatiq-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
