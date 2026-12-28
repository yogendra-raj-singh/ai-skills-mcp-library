---
type: mcp
category: Travel & Maps
name: campertunity/mcp-server
repo: campertunity/mcp-server
official: true
source: https://github.com/campertunity/mcp-server
tags: [mcp, travel-maps]
---

# campertunity/mcp-server

> [!info] Small context
> Search campgrounds worldwide on Campertunity, check availability and get booking links.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [campertunity/mcp-server](https://github.com/campertunity/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Search campgrounds worldwide on Campertunity, check availability and get booking links.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "campertunity - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
