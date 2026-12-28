---
type: mcp
category: Travel & Maps
name: MantaCodeDevs/mcp-mynextadventure
repo: MantaCodeDevs/mcp-mynextadventure
official: true
source: https://github.com/MantaCodeDevs/mcp-mynextadventure
tags: [mcp, travel-maps]
---

# MantaCodeDevs/mcp-mynextadventure

> [!info] Small context
> Official My Next Adventure trip planner: create trips and variants, add destinations, stays, transport and events, compare costs, and share a link.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [MantaCodeDevs/mcp-mynextadventure](https://github.com/MantaCodeDevs/mcp-mynextadventure)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Official My Next Adventure trip planner: create trips and variants, add destinations, stays, transport and events, compare costs, and share a link.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mantacodedevs - mcp-mynextadventure": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
