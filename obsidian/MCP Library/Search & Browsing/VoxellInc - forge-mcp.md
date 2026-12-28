---
type: mcp
category: Search & Browsing
name: VoxellInc/forge-mcp
repo: VoxellInc/forge-mcp
official: true
source: https://github.com/VoxellInc/forge-mcp
tags: [mcp, search-browsing]
---

# VoxellInc/forge-mcp

> [!info] Small context
> Generate vector embeddings for semantic search and RAG with Forge, Voxell's text-embedding API, including Matryoshka truncation.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [VoxellInc/forge-mcp](https://github.com/VoxellInc/forge-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Generate vector embeddings for semantic search and RAG with Forge, Voxell's text-embedding API, including Matryoshka truncation.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "voxellinc - forge-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
