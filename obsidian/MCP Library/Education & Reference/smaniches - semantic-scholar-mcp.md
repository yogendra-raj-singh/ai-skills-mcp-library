---
type: mcp
category: Education & Reference
name: smaniches/semantic-scholar-mcp
repo: smaniches/semantic-scholar-mcp
official: false
source: https://github.com/smaniches/semantic-scholar-mcp
tags: [mcp, education-reference]
---

# smaniches/semantic-scholar-mcp

> [!info] Small context
> Semantic Scholar academic papers: search, paper and author retrieval, citation-graph traversal and recommendations.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [smaniches/semantic-scholar-mcp](https://github.com/smaniches/semantic-scholar-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Semantic Scholar academic papers: search, paper and author retrieval, citation-graph traversal and recommendations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smaniches - semantic-scholar-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
