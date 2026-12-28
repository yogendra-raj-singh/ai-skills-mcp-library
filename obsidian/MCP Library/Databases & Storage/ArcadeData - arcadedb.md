---
type: mcp
category: Databases & Storage
name: ArcadeData/arcadedb
repo: ArcadeData/arcadedb
official: true
source: https://github.com/ArcadeData/arcadedb
tags: [mcp, databases-storage]
---

# ArcadeData/arcadedb

> [!info] Small context
> Built into ArcadeDB, a multi-model database (graph, document, key-value, time-series, vector) with SQL, Cypher, Gremlin and MongoDB QL support.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [ArcadeData/arcadedb](https://github.com/ArcadeData/arcadedb)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Built into ArcadeDB, a multi-model database (graph, document, key-value, time-series, vector) with SQL, Cypher, Gremlin and MongoDB QL support.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "arcadedata - arcadedb": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
