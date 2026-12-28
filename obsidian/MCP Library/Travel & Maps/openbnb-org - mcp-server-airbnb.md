---
type: mcp
category: Travel & Maps
name: openbnb-org/mcp-server-airbnb
repo: openbnb-org/mcp-server-airbnb
official: false
source: https://github.com/openbnb-org/mcp-server-airbnb
tags: [mcp, travel-maps]
---

# openbnb-org/mcp-server-airbnb

> [!info] Small context
> Search Airbnb and get listing details.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [openbnb-org/mcp-server-airbnb](https://github.com/openbnb-org/mcp-server-airbnb)
- **Official / reference server:** —
- **Listed under:** Travel & Transportation

## What it does
Search Airbnb and get listing details.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "openbnb-org - mcp-server-airbnb": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
