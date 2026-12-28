---
type: mcp
category: Databases & Storage
name: chroma-core/chroma-mcp
repo: chroma-core/chroma-mcp
official: true
source: https://github.com/chroma-core/chroma-mcp
tags: [mcp, databases-storage]
---

# chroma-core/chroma-mcp

> [!info] Small context
> Access local and cloud Chroma instances for retrieval.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [chroma-core/chroma-mcp](https://github.com/chroma-core/chroma-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Access local and cloud Chroma instances for retrieval.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "chroma-core - chroma-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
