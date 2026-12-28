---
type: mcp
category: Weather & Environment
name: vinvuk/apiverket-mcp
repo: vinvuk/apiverket-mcp
official: false
source: https://github.com/vinvuk/apiverket-mcp
tags: [mcp, weather-environment]
---

# vinvuk/apiverket-mcp

> [!info] Small context
> Query Swedish public data through Apiverket, including company data, SCB statistics, weather, transport and more.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [vinvuk/apiverket-mcp](https://github.com/vinvuk/apiverket-mcp)
- **Official / reference server:** —
- **Listed under:** Data Platforms

## What it does
Query Swedish public data through Apiverket, including company data, SCB statistics, weather, transport and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vinvuk - apiverket-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
