---
type: mcp
category: Notes & Knowledge
name: apecloud/ApeRAG
repo: apecloud/ApeRAG
official: false
source: https://github.com/apecloud/ApeRAG
tags: [mcp, notes-knowledge]
---

# apecloud/ApeRAG

> [!info] Small context
> RAG platform combining Graph RAG, vector search and full-text search for building knowledge graphs and context engineering.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [apecloud/ApeRAG](https://github.com/apecloud/ApeRAG)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
RAG platform combining Graph RAG, vector search and full-text search for building knowledge graphs and context engineering.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "apecloud - aperag": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
