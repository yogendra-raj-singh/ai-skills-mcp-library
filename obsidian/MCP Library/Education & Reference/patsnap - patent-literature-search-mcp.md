---
type: mcp
category: Education & Reference
name: patsnap/patent-literature-search-mcp
repo: patsnap/patent-literature-search-mcp
official: false
source: https://github.com/patsnap/patent-literature-search-mcp
tags: [mcp, education-reference]
---

# patsnap/patent-literature-search-mcp

> [!info] Small context
> Natural-language patent and scientific literature search via Patsnap: semantic and BM25 search, structured filters and record retrieval.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [patsnap/patent-literature-search-mcp](https://github.com/patsnap/patent-literature-search-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Natural-language patent and scientific literature search via Patsnap: semantic and BM25 search, structured filters and record retrieval.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "patsnap - patent-literature-search-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
