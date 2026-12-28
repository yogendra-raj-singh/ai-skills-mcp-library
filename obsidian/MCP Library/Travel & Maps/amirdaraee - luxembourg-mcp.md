---
type: mcp
category: Travel & Maps
name: amirdaraee/luxembourg-mcp
repo: amirdaraee/luxembourg-mcp
official: true
source: https://github.com/amirdaraee/luxembourg-mcp
tags: [mcp, travel-maps]
---

# amirdaraee/luxembourg-mcp

> [!info] Small context
> Luxembourg public data: laws, statistics, live parking and traffic, weather alerts, environment, parliament, geodata, GTFS stops and the open-data catalogue.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [amirdaraee/luxembourg-mcp](https://github.com/amirdaraee/luxembourg-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Luxembourg public data: laws, statistics, live parking and traffic, weather alerts, environment, parliament, geodata, GTFS stops and the open-data catalogue.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "amirdaraee - luxembourg-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
