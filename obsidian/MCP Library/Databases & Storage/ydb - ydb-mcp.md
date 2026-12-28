---
type: mcp
category: Databases & Storage
name: ydb/ydb-mcp
repo: ydb-platform/ydb-mcp
official: true
source: https://github.com/ydb-platform/ydb-mcp
tags: [mcp, databases-storage]
---

# ydb/ydb-mcp

> [!info] Small context
> Interact with YDB databases.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [ydb/ydb-mcp](https://github.com/ydb-platform/ydb-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Interact with YDB databases.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ydb - ydb-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
