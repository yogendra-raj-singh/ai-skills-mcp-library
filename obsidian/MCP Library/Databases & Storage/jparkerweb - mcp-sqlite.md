---
type: mcp
category: Databases & Storage
name: jparkerweb/mcp-sqlite
repo: jparkerweb/mcp-sqlite
official: false
source: https://github.com/jparkerweb/mcp-sqlite
tags: [mcp, databases-storage]
---

# jparkerweb/mcp-sqlite

> [!info] Small context
> Interact with SQLite databases.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [jparkerweb/mcp-sqlite](https://github.com/jparkerweb/mcp-sqlite)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
Interact with SQLite databases.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jparkerweb - mcp-sqlite": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
