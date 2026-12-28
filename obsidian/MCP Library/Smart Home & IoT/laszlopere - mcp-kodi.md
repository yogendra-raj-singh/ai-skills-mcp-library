---
type: mcp
category: Smart Home & IoT
name: laszlopere/mcp-kodi
repo: laszlopere/mcp-kodi
official: false
source: https://github.com/laszlopere/mcp-kodi
tags: [mcp, smart-home-iot]
---

# laszlopere/mcp-kodi

> [!info] Small context
> Control Kodi media players via JSON-RPC: playback, volume, library search, queue management and playback history across multiple instances.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [laszlopere/mcp-kodi](https://github.com/laszlopere/mcp-kodi)
- **Official / reference server:** —
- **Listed under:** Home Automation

## What it does
Control Kodi media players via JSON-RPC: playback, volume, library search, queue management and playback history across multiple instances.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "laszlopere - mcp-kodi": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
