---
type: mcp
category: Weather & Environment
name: vikramgorla/mcp-swiss
repo: vikramgorla/mcp-swiss
official: false
source: https://github.com/vikramgorla/mcp-swiss
tags: [mcp, weather-environment]
---

# vikramgorla/mcp-swiss

> [!info] Small context
> Swiss open data: transport, weather, geodata, companies, parliament and more.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [vikramgorla/mcp-swiss](https://github.com/vikramgorla/mcp-swiss)
- **Official / reference server:** —
- **Listed under:** Data Platforms

## What it does
Swiss open data: transport, weather, geodata, companies, parliament and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vikramgorla - mcp-swiss": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
