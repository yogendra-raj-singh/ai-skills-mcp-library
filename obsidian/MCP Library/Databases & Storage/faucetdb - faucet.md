---
type: mcp
category: Databases & Storage
name: faucetdb/faucet
repo: faucetdb/faucet
official: true
source: https://github.com/faucetdb/faucet
tags: [mcp, databases-storage]
---

# faucetdb/faucet

> [!info] Small context
> Turn PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, SQLite or Snowflake into MCP tools and a REST API, with API keys and per-table role-based access.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [faucetdb/faucet](https://github.com/faucetdb/faucet)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Turn PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, SQLite or Snowflake into MCP tools and a REST API, with API keys and per-table role-based access.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "faucetdb - faucet": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
