---
type: mcp
category: Education & Reference
name: YGao2005/scholar-feed-mcp
repo: YGao2005/scholar-feed-mcp
official: false
source: https://github.com/YGao2005/scholar-feed-mcp
tags: [mcp, education-reference]
---

# YGao2005/scholar-feed-mcp

> [!info] Small context
> Semantic search over CS and AI papers with citation-graph traversal, full-text extraction, embeddings and BibTeX export.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [YGao2005/scholar-feed-mcp](https://github.com/YGao2005/scholar-feed-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Semantic search over CS and AI papers with citation-graph traversal, full-text extraction, embeddings and BibTeX export.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ygao2005 - scholar-feed-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
