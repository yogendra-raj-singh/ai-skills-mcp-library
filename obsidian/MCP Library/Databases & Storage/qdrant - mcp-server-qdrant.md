---
type: mcp
category: Databases & Storage
name: qdrant/mcp-server-qdrant
repo: qdrant/mcp-server-qdrant
official: false
source: https://github.com/qdrant/mcp-server-qdrant
tags: [mcp, databases-storage]
---

# qdrant/mcp-server-qdrant

> [!info] Small context
> Qdrant integration.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [qdrant/mcp-server-qdrant](https://github.com/qdrant/mcp-server-qdrant)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
Qdrant integration.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "qdrant - mcp-server-qdrant": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
