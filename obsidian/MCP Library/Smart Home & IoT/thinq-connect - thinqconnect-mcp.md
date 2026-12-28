---
type: mcp
category: Smart Home & IoT
name: thinq-connect/thinqconnect-mcp
repo: thinq-connect/thinqconnect-mcp
official: true
source: https://github.com/thinq-connect/thinqconnect-mcp
tags: [mcp, smart-home-iot]
---

# thinq-connect/thinqconnect-mcp

> [!info] Small context
> Interact with LG ThinQ smart home devices and appliances through ThinQ Connect.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [thinq-connect/thinqconnect-mcp](https://github.com/thinq-connect/thinqconnect-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Other Tools and Integrations

## What it does
Interact with LG ThinQ smart home devices and appliances through ThinQ Connect.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thinq-connect - thinqconnect-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
