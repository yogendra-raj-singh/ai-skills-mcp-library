---
type: mcp
category: Weather & Environment
name: johnneerdael/netskope-mcp
repo: johnneerdael/netskope-mcp
official: false
source: https://github.com/johnneerdael/netskope-mcp
tags: [mcp, weather-environment]
---

# johnneerdael/netskope-mcp

> [!info] Small context
> Access Netskope Private Access components within an NPA environment, with setup details and usage examples.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [johnneerdael/netskope-mcp](https://github.com/johnneerdael/netskope-mcp)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Access Netskope Private Access components within an NPA environment, with setup details and usage examples.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "johnneerdael - netskope-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
