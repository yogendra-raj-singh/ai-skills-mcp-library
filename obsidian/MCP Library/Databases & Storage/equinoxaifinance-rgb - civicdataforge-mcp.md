---
type: mcp
category: Databases & Storage
name: equinoxaifinance-rgb/civicdataforge-mcp
repo: equinoxaifinance-rgb/civicdataforge-mcp
official: true
source: https://github.com/equinoxaifinance-rgb/civicdataforge-mcp
tags: [mcp, databases-storage]
---

# equinoxaifinance-rgb/civicdataforge-mcp

> [!info] Small context
> US government records (short-term rental permits, lodging licenses, property violations, healthcare exclusions, EPA ECHO) and Norwegian company data.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [equinoxaifinance-rgb/civicdataforge-mcp](https://github.com/equinoxaifinance-rgb/civicdataforge-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Platforms

## What it does
US government records (short-term rental permits, lodging licenses, property violations, healthcare exclusions, EPA ECHO) and Norwegian company data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "equinoxaifinance-rgb - civicdataforge-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
