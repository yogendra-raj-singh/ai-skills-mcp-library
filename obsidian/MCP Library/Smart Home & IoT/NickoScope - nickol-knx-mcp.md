---
type: mcp
category: Smart Home & IoT
name: NickoScope/nickol-knx-mcp
repo: NickoScope/nickol-knx-mcp
official: false
source: https://github.com/NickoScope/nickol-knx-mcp
tags: [mcp, smart-home-iot]
---

# NickoScope/nickol-knx-mcp

> [!info] Small context
> Design-time KNX/ETS6 assistant: read-only .knxproj parsing, DPT, naming and command/status validation, and Home Assistant YAML and ETS exports.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [NickoScope/nickol-knx-mcp](https://github.com/NickoScope/nickol-knx-mcp)
- **Official / reference server:** —
- **Listed under:** Home Automation

## What it does
Design-time KNX/ETS6 assistant: read-only .knxproj parsing, DPT, naming and command/status validation, and Home Assistant YAML and ETS exports.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nickoscope - nickol-knx-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
