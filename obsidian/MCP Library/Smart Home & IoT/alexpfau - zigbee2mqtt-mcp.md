---
type: mcp
category: Smart Home & IoT
name: alexpfau/zigbee2mqtt-mcp
repo: alexpfau/zigbee2mqtt-mcp
official: false
source: https://github.com/alexpfau/zigbee2mqtt-mcp
tags: [mcp, smart-home-iot]
---

# alexpfau/zigbee2mqtt-mcp

> [!info] Small context
> Administer Zigbee2MQTT via its MQTT bridge API: network health reports, mesh topology, pairing, binding, reporting intervals and device options.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [alexpfau/zigbee2mqtt-mcp](https://github.com/alexpfau/zigbee2mqtt-mcp)
- **Official / reference server:** —
- **Listed under:** Home Automation

## What it does
Administer Zigbee2MQTT via its MQTT bridge API: network health reports, mesh topology, pairing, binding, reporting intervals and device options.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alexpfau - zigbee2mqtt-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
