---
type: mcp
category: Smart Home & IoT
name: ober37/ac-infinity-mcp
repo: ober37/ac-infinity-mcp
official: false
source: https://github.com/ober37/ac-infinity-mcp
tags: [mcp, smart-home-iot]
---

# ober37/ac-infinity-mcp

> [!info] Small context
> Monitor and automate AC Infinity grow controllers: live sensor data and history, VPD/temperature/humidity automations, port control and scheduling.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [ober37/ac-infinity-mcp](https://github.com/ober37/ac-infinity-mcp)
- **Official / reference server:** —
- **Listed under:** Home Automation

## What it does
Monitor and automate AC Infinity grow controllers: live sensor data and history, VPD/temperature/humidity automations, port control and scheduling.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ober37 - ac-infinity-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
