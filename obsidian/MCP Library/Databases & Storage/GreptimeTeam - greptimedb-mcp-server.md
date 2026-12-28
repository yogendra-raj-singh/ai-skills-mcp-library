---
type: mcp
category: Databases & Storage
name: GreptimeTeam/greptimedb-mcp-server
repo: GreptimeTeam/greptimedb-mcp-server
official: false
source: https://github.com/GreptimeTeam/greptimedb-mcp-server
tags: [mcp, databases-storage]
---

# GreptimeTeam/greptimedb-mcp-server

> [!info] Small context
> Query GreptimeDB.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [GreptimeTeam/greptimedb-mcp-server](https://github.com/GreptimeTeam/greptimedb-mcp-server)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
Query GreptimeDB.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "greptimeteam - greptimedb-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
