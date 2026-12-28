---
type: mcp
category: Travel & Maps
name: cobanov/teslamate-mcp
repo: cobanov/teslamate-mcp
official: false
source: https://github.com/cobanov/teslamate-mcp
tags: [mcp, travel-maps]
---

# cobanov/teslamate-mcp

> [!info] Small context
> Query Tesla vehicle data and analytics from your TeslaMate database.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [cobanov/teslamate-mcp](https://github.com/cobanov/teslamate-mcp)
- **Official / reference server:** —
- **Listed under:** Travel & Transportation

## What it does
Query Tesla vehicle data and analytics from your TeslaMate database.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cobanov - teslamate-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
