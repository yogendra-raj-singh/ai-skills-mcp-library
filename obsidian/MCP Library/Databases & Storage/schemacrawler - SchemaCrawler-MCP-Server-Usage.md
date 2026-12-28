---
type: mcp
category: Databases & Storage
name: schemacrawler/SchemaCrawler-MCP-Server-Usage
repo: schemacrawler/SchemaCrawler-MCP-Server-Usage
official: true
source: https://github.com/schemacrawler/SchemaCrawler-MCP-Server-Usage
tags: [mcp, databases-storage]
---

# schemacrawler/SchemaCrawler-MCP-Server-Usage

> [!info] Small context
> Connect to any relational database to get valid SQL and ask questions about the schema, such as what a column prefix means.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [schemacrawler/SchemaCrawler-MCP-Server-Usage](https://github.com/schemacrawler/SchemaCrawler-MCP-Server-Usage)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Connect to any relational database to get valid SQL and ask questions about the schema, such as what a column prefix means.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "schemacrawler - schemacrawler-mcp-server-usage": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
