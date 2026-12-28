---
type: mcp
category: Smart Home & IoT
name: apiarya/wemo-mcp-server
repo: apiarya/wemo-mcp-server
official: false
source: https://github.com/apiarya/wemo-mcp-server
tags: [mcp, smart-home-iot]
---

# apiarya/wemo-mcp-server

> [!info] Small context
> Local control of WeMo smart home devices without the cloud: discovery, dimmer brightness, device renaming and HomeKit codes.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [apiarya/wemo-mcp-server](https://github.com/apiarya/wemo-mcp-server)
- **Official / reference server:** —
- **Listed under:** Home Automation

## What it does
Local control of WeMo smart home devices without the cloud: discovery, dimmer brightness, device renaming and HomeKit codes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "apiarya - wemo-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
