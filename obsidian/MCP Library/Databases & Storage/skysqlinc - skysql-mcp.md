---
type: mcp
category: Databases & Storage
name: skysqlinc/skysql-mcp
repo: skysqlinc/skysql-mcp
official: true
source: https://github.com/skysqlinc/skysql-mcp
tags: [mcp, databases-storage]
---

# skysqlinc/skysql-mcp

> [!info] Small context
> Launch and delete serverless MariaDB Cloud databases, execute SQL and use database-level AI agents for text-to-SQL and conversations.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [skysqlinc/skysql-mcp](https://github.com/skysqlinc/skysql-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Launch and delete serverless MariaDB Cloud databases, execute SQL and use database-level AI agents for text-to-SQL and conversations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "skysqlinc - skysql-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
