---
type: mcp
category: Databases & Storage
name: hydrolix/mcp-hydrolix
repo: hydrolix/mcp-hydrolix
official: true
source: https://github.com/hydrolix/mcp-hydrolix
tags: [mcp, databases-storage]
---

# hydrolix/mcp-hydrolix

> [!info] Small context
> Hydrolix time-series datalake integration with schema exploration and query capabilities.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [hydrolix/mcp-hydrolix](https://github.com/hydrolix/mcp-hydrolix)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Hydrolix time-series datalake integration with schema exploration and query capabilities.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hydrolix - mcp-hydrolix": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
