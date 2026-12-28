---
type: mcp
category: Notes & Knowledge
name: Dan8Oren/mcp-apple-notes
repo: Dan8Oren/mcp-apple-notes
official: false
source: https://github.com/Dan8Oren/mcp-apple-notes
tags: [mcp, notes-knowledge]
---

# Dan8Oren/mcp-apple-notes

> [!info] Small context
> Local semantic search and RAG over Apple Notes with on-device embeddings, full CRUD, folder management and fuzzy title matching.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [Dan8Oren/mcp-apple-notes](https://github.com/Dan8Oren/mcp-apple-notes)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Local semantic search and RAG over Apple Notes with on-device embeddings, full CRUD, folder management and fuzzy title matching.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dan8oren - mcp-apple-notes": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
