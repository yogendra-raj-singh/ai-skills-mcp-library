---
type: mcp
category: Weather & Environment
name: boldsign/boldsign-mcp
repo: boldsign/boldsign-mcp
official: false
source: https://github.com/boldsign/boldsign-mcp
tags: [mcp, weather-environment]
---

# boldsign/boldsign-mcp

> [!info] Small context
> Search, request and manage e-signature contracts with BoldSign.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [boldsign/boldsign-mcp](https://github.com/boldsign/boldsign-mcp)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Search, request and manage e-signature contracts with BoldSign.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "boldsign - boldsign-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
