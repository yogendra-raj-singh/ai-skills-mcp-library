---
type: mcp
category: Databases & Storage
name: davewind/mysql-mcp-server
repo: dave-wind/mysql-mcp-server
official: false
source: https://github.com/dave-wind/mysql-mcp-server
tags: [mcp, databases-storage]
---

# davewind/mysql-mcp-server

> [!info] Small context
> Read-only MySQL database access.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [davewind/mysql-mcp-server](https://github.com/dave-wind/mysql-mcp-server)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
Read-only MySQL database access.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "davewind - mysql-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
