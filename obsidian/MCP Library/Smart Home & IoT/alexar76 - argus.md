---
type: mcp
category: Smart Home & IoT
name: alexar76/argus
repo: alexar76/argus
official: true
source: https://github.com/alexar76/argus
tags: [mcp, smart-home-iot]
---

# alexar76/argus

> [!info] Small context
> Query ARGUS-3 and check its status; WARDEN vets third-party MCP servers with a scored firewall, tool-definition pinning and drift detection.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [alexar76/argus](https://github.com/alexar76/argus)
- **Official / reference server:** ✅ yes
- **Listed under:** Security

## What it does
Query ARGUS-3 and check its status; WARDEN vets third-party MCP servers with a scored firewall, tool-definition pinning and drift detection.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alexar76 - argus": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
