---
type: mcp
category: Smart Home & IoT
name: Archaofan/xusbcan-cli
repo: Archaofan/xusbcan-cli
official: false
source: https://github.com/Archaofan/xusbcan-cli
tags: [mcp, smart-home-iot]
---

# Archaofan/xusbcan-cli

> [!info] Small context
> Bench CAN for AI agents via CLI/MCP on python-can: send, receive, monitor and bounded periodic on authorized benches; local stdio, user-supplied drivers.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [Archaofan/xusbcan-cli](https://github.com/Archaofan/xusbcan-cli)
- **Official / reference server:** —
- **Listed under:** Industrial & IoT

## What it does
Bench CAN for AI agents via CLI/MCP on python-can: send, receive, monitor and bounded periodic on authorized benches; local stdio, user-supplied drivers.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "archaofan - xusbcan-cli": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
