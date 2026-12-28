---
type: mcp
category: Weather & Environment
name: louiscklaw/hko-mcp
repo: louiscklaw/hko-mcp
official: false
source: https://github.com/louiscklaw/hko-mcp
tags: [mcp, weather-environment]
---

# louiscklaw/hko-mcp

> [!info] Small context
> Basic demo of fetching weather from the Hong Kong Observatory.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [louiscklaw/hko-mcp](https://github.com/louiscklaw/hko-mcp)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Basic demo of fetching weather from the Hong Kong Observatory.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "louiscklaw - hko-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
