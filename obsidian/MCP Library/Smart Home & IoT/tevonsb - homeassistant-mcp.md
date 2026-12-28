---
type: mcp
category: Smart Home & IoT
name: tevonsb/homeassistant-mcp
repo: tevonsb/homeassistant-mcp
official: false
source: https://github.com/tevonsb/homeassistant-mcp
tags: [mcp, smart-home-iot]
---

# tevonsb/homeassistant-mcp

> [!info] Small context
> Access Home Assistant data and control devices such as lights, switches and thermostats.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [tevonsb/homeassistant-mcp](https://github.com/tevonsb/homeassistant-mcp)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Access Home Assistant data and control devices such as lights, switches and thermostats.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tevonsb - homeassistant-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
