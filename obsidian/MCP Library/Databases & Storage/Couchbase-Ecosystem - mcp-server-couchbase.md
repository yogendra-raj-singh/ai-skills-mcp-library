---
type: mcp
category: Databases & Storage
name: Couchbase-Ecosystem/mcp-server-couchbase
repo: Couchbase-Ecosystem/mcp-server-couchbase
official: true
source: https://github.com/Couchbase-Ecosystem/mcp-server-couchbase
tags: [mcp, databases-storage]
---

# Couchbase-Ecosystem/mcp-server-couchbase

> [!info] Small context
> Unified access to Couchbase Capella and self-managed clusters for document operations, SQL++ queries and natural-language data analysis.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [Couchbase-Ecosystem/mcp-server-couchbase](https://github.com/Couchbase-Ecosystem/mcp-server-couchbase)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Unified access to Couchbase Capella and self-managed clusters for document operations, SQL++ queries and natural-language data analysis.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "couchbase-ecosystem - mcp-server-couchbase": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
