---
type: mcp
category: Databases & Storage
name: questdb/mcp-server-questdb
repo: questdb/mcp-server-questdb
official: true
source: https://github.com/questdb/mcp-server-questdb
tags: [mcp, databases-storage]
---

# questdb/mcp-server-questdb

> [!info] Small context
> Drive the QuestDB Web Console: notebook cells, SQL queries and charts on live time-series data.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [questdb/mcp-server-questdb](https://github.com/questdb/mcp-server-questdb)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Drive the QuestDB Web Console: notebook cells, SQL queries and charts on live time-series data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "questdb - mcp-server-questdb": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
