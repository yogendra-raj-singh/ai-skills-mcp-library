---
type: mcp
category: Smart Home & IoT
name: claymore666/debmatic-mcp
repo: claymore666/debmatic-mcp
official: false
source: https://github.com/claymore666/debmatic-mcp
tags: [mcp, smart-home-iot]
---

# claymore666/debmatic-mcp

> [!info] Small context
> Control a HomeMatic/debmatic CCU: switch and dim actuators, read sensors and system variables, run programs and manage rooms, links and devices.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [claymore666/debmatic-mcp](https://github.com/claymore666/debmatic-mcp)
- **Official / reference server:** —
- **Listed under:** Home Automation

## What it does
Control a HomeMatic/debmatic CCU: switch and dim actuators, read sensors and system variables, run programs and manage rooms, links and devices.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "claymore666 - debmatic-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
