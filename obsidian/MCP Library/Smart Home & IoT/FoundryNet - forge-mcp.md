---
type: mcp
category: Smart Home & IoT
name: FoundryNet/forge-mcp
repo: FoundryNet/forge-mcp
official: false
source: https://github.com/FoundryNet/forge-mcp
tags: [mcp, smart-home-iot]
---

# FoundryNet/forge-mcp

> [!info] Small context
> Connect AI agents to industrial equipment across protocols and manufacturers: cross-OEM telemetry normalization, health index and failure prediction.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [FoundryNet/forge-mcp](https://github.com/FoundryNet/forge-mcp)
- **Official / reference server:** —
- **Listed under:** Industrial & IoT

## What it does
Connect AI agents to industrial equipment across protocols and manufacturers: cross-OEM telemetry normalization, health index and failure prediction.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "foundrynet - forge-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
