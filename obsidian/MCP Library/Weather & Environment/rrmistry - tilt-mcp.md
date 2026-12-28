---
type: mcp
category: Weather & Environment
name: rrmistry/tilt-mcp
repo: rrmistry/tilt-mcp
official: false
source: https://github.com/rrmistry/tilt-mcp
tags: [mcp, weather-environment]
---

# rrmistry/tilt-mcp

> [!info] Small context
> Access Tilt resources, logs and management operations for Kubernetes development environments.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [rrmistry/tilt-mcp](https://github.com/rrmistry/tilt-mcp)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Access Tilt resources, logs and management operations for Kubernetes development environments.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rrmistry - tilt-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
