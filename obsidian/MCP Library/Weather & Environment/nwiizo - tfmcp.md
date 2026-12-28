---
type: mcp
category: Weather & Environment
name: nwiizo/tfmcp
repo: nwiizo/tfmcp
official: false
source: https://github.com/nwiizo/tfmcp
tags: [mcp, weather-environment]
---

# nwiizo/tfmcp

> [!info] Small context
> Manage Terraform environments: read configurations, analyze plans, apply configurations and manage state.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [nwiizo/tfmcp](https://github.com/nwiizo/tfmcp)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Manage Terraform environments: read configurations, analyze plans, apply configurations and manage state.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nwiizo - tfmcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
