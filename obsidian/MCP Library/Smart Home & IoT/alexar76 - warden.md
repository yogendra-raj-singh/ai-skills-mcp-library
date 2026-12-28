---
type: mcp
category: Smart Home & IoT
name: alexar76/warden
repo: alexar76/warden
official: false
source: https://github.com/alexar76/warden
tags: [mcp, smart-home-iot]
---

# alexar76/warden

> [!info] Small context
> MCP security firewall: static tool-definition scanning, a signed threat feed, origin checks and pinning before third-party tools reach the model.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [alexar76/warden](https://github.com/alexar76/warden)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
MCP security firewall: static tool-definition scanning, a signed threat feed, origin checks and pinning before third-party tools reach the model.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alexar76 - warden": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
