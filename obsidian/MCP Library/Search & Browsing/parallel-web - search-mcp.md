---
type: mcp
category: Search & Browsing
name: parallel-web/search-mcp
repo: parallel-web/search-mcp
official: false
source: https://github.com/parallel-web/search-mcp
tags: [mcp, search-browsing]
---

# parallel-web/search-mcp

> [!info] Small context
> Web search for AI via Parallel.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [parallel-web/search-mcp](https://github.com/parallel-web/search-mcp)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Web search for AI via Parallel.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "parallel-web - search-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
