---
type: mcp
category: Smart Home & IoT
name: Tommertom/plugwise-mcp
repo: Tommertom/plugwise-mcp
official: false
source: https://github.com/Tommertom/plugwise-mcp
tags: [mcp, smart-home-iot]
---

# Tommertom/plugwise-mcp

> [!info] Small context
> Local Plugwise smart home control: network discovery, thermostats, switches, smart plugs, multi-hub management and real-time climate and energy tracking.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [Tommertom/plugwise-mcp](https://github.com/Tommertom/plugwise-mcp)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Local Plugwise smart home control: network discovery, thermostats, switches, smart plugs, multi-hub management and real-time climate and energy tracking.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tommertom - plugwise-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
