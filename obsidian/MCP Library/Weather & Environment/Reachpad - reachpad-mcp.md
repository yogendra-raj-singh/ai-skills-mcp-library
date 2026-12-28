---
type: mcp
category: Weather & Environment
name: Reachpad/reachpad-mcp
repo: Reachpad/reachpad-mcp
official: true
source: https://github.com/Reachpad/reachpad-mcp
tags: [mcp, weather-environment]
---

# Reachpad/reachpad-mcp

> [!info] Small context
> Persistent cloud dev environments for coding agents: create, run commands, checkpoint and fork, with files, services and terminal state kept between calls.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [Reachpad/reachpad-mcp](https://github.com/Reachpad/reachpad-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Code Execution

## What it does
Persistent cloud dev environments for coding agents: create, run commands, checkpoint and fork, with files, services and terminal state kept between calls.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "reachpad - reachpad-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
