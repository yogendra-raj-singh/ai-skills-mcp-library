---
type: mcp
category: Databases & Storage
name: slotix/dbconvert-streams-public
repo: slotix/dbconvert-streams-public
official: true
source: https://github.com/slotix/dbconvert-streams-public
tags: [mcp, databases-storage]
---

# slotix/dbconvert-streams-public

> [!info] Small context
> Read-only SQL across PostgreSQL, MySQL, S3-compatible storage and Parquet/CSV/JSON files, with cross-source joins federated by DuckDB.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [slotix/dbconvert-streams-public](https://github.com/slotix/dbconvert-streams-public)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Read-only SQL across PostgreSQL, MySQL, S3-compatible storage and Parquet/CSV/JSON files, with cross-source joins federated by DuckDB.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "slotix - dbconvert-streams-public": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
