---
type: mcp
category: Smart Home & IoT
name: zerostack-rf/zerostack-mcp
repo: zerostack-rf/zerostack-mcp
official: true
source: https://github.com/zerostack-rf/zerostack-mcp
tags: [mcp, smart-home-iot]
---

# zerostack-rf/zerostack-mcp

> [!info] Small context
> Deterministic root-cause diagnostics for Zigbee2MQTT, Home Assistant ZHA, OpenThread, and IEEE 802.15.4 logs, silicon register decoding for TI SimpleLink F2 and Silicon Labs EFR32 coordinators, mesh capacity checks, and `DWT->CYCCNT` benchmarks.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [zerostack-rf/zerostack-mcp](https://github.com/zerostack-rf/zerostack-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Home Automation

## What it does
Deterministic root-cause diagnostics for Zigbee2MQTT, Home Assistant ZHA, OpenThread, and IEEE 802.15.4 logs, silicon register decoding for TI SimpleLink F2 and Silicon Labs EFR32 coordinators, mesh capacity checks, and `DWT->CYCCNT` benchmarks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "zerostack-rf - zerostack-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
