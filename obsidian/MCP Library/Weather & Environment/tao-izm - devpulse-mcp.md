---
type: mcp
category: Weather & Environment
name: tao-izm/devpulse-mcp
repo: tao-izm/devpulse-mcp
official: false
source: https://github.com/tao-izm/devpulse-mcp
tags: [mcp, weather-environment]
---

# tao-izm/devpulse-mcp

> [!info] Small context
> Real-time diagnostic snapshot of the local dev environment: framework, running services, recent errors and git state.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [tao-izm/devpulse-mcp](https://github.com/tao-izm/devpulse-mcp)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
Real-time diagnostic snapshot of the local dev environment: framework, running services, recent errors and git state.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tao-izm - devpulse-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
