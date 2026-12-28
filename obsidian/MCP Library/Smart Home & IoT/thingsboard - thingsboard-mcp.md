---
type: mcp
category: Smart Home & IoT
name: thingsboard/thingsboard-mcp
repo: thingsboard/thingsboard-mcp
official: true
source: https://github.com/thingsboard/thingsboard-mcp
tags: [mcp, smart-home-iot]
---

# thingsboard/thingsboard-mcp

> [!info] Small context
> Natural language interface to your ThingsBoard IoT platform.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [thingsboard/thingsboard-mcp](https://github.com/thingsboard/thingsboard-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Other Tools and Integrations

## What it does
Natural language interface to your ThingsBoard IoT platform.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thingsboard - thingsboard-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
