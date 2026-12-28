---
type: mcp
category: Travel & Maps
name: edkearth/mcp
repo: edkearth/mcp
official: true
source: https://github.com/edkearth/mcp
tags: [mcp, travel-maps]
---

# edkearth/mcp

> [!info] Small context
> EDK-1, a spatial model for the physical world: find places and areas in plain language (visible features from street imagery, permits, 311, crashes, income or flood depth), inspect any point, route around hazards, and watch areas for new events.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [edkearth/mcp](https://github.com/edkearth/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Location Services

## What it does
EDK-1, a spatial model for the physical world: find places and areas in plain language (visible features from street imagery, permits, 311, crashes, income or flood depth), inspect any point, route around hazards, and watch areas for new events.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "edkearth - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
