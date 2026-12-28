---
type: mcp
category: Search & Browsing
name: andybrandt/mcp-simple-arxiv
repo: andybrandt/mcp-simple-arxiv
official: false
source: https://github.com/andybrandt/mcp-simple-arxiv
tags: [mcp, search-browsing]
---

# andybrandt/mcp-simple-arxiv

> [!info] Small context
> Search and read papers from arXiv.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [andybrandt/mcp-simple-arxiv](https://github.com/andybrandt/mcp-simple-arxiv)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search and read papers from arXiv.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "andybrandt - mcp-simple-arxiv": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
