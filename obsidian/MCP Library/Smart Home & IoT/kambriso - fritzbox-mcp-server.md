---
type: mcp
category: Smart Home & IoT
name: kambriso/fritzbox-mcp-server
repo: kambriso/fritzbox-mcp-server
official: false
source: https://github.com/kambriso/fritzbox-mcp-server
tags: [mcp, smart-home-iot]
---

# kambriso/fritzbox-mcp-server

> [!info] Small context
> Control AVM FRITZ!Box routers: manage devices, Wi-Fi, network settings and parental controls, and schedule time-delayed actions.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [kambriso/fritzbox-mcp-server](https://github.com/kambriso/fritzbox-mcp-server)
- **Official / reference server:** —
- **Listed under:** Home Automation

## What it does
Control AVM FRITZ!Box routers: manage devices, Wi-Fi, network settings and parental controls, and schedule time-delayed actions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kambriso - fritzbox-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
