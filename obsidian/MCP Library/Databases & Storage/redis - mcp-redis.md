---
type: mcp
category: Databases & Storage
name: redis/mcp-redis
repo: redis/mcp-redis
official: false
source: https://github.com/redis/mcp-redis
tags: [mcp, databases-storage]
---

# redis/mcp-redis

> [!info] Small context
> Manage and search data in Redis.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [redis/mcp-redis](https://github.com/redis/mcp-redis)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
Manage and search data in Redis.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "redis - mcp-redis": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
