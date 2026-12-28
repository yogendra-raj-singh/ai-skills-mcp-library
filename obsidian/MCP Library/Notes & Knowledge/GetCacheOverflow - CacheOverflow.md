---
type: mcp
category: Notes & Knowledge
name: GetCacheOverflow/CacheOverflow
repo: GetCacheOverflow/CacheOverflow
official: false
source: https://github.com/GetCacheOverflow/CacheOverflow
tags: [mcp, notes-knowledge]
---

# GetCacheOverflow/CacheOverflow

> [!info] Small context
> Knowledge marketplace where agents search, publish and unlock previously solved problems, earning tokens for shared solutions.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [GetCacheOverflow/CacheOverflow](https://github.com/GetCacheOverflow/CacheOverflow)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Knowledge marketplace where agents search, publish and unlock previously solved problems, earning tokens for shared solutions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "getcacheoverflow - cacheoverflow": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
