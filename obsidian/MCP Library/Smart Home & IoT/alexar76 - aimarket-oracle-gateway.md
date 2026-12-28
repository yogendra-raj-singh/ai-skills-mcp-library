---
type: mcp
category: Smart Home & IoT
name: alexar76/aimarket-oracle-gateway
repo: alexar76/aimarket-oracle-gateway
official: false
source: https://github.com/alexar76/aimarket-oracle-gateway
tags: [mcp, smart-home-iot]
---

# alexar76/aimarket-oracle-gateway

> [!info] Small context
> Verifiable oracle tools via AIMarket Hub: Platon VRF randomness, Chronos VDF computation and verification, and LUMEN reputation scores.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [alexar76/aimarket-oracle-gateway](https://github.com/alexar76/aimarket-oracle-gateway)
- **Official / reference server:** —
- **Listed under:** Security

## What it does
Verifiable oracle tools via AIMarket Hub: Platon VRF randomness, Chronos VDF computation and verification, and LUMEN reputation scores.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alexar76 - aimarket-oracle-gateway": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
