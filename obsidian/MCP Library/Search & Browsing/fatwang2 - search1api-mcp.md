---
type: mcp
category: Search & Browsing
name: fatwang2/search1api-mcp
repo: fatwang2/search1api-mcp
official: false
source: https://github.com/fatwang2/search1api-mcp
tags: [mcp, search-browsing]
---

# fatwang2/search1api-mcp

> [!info] Small context
> Web search via Search1API.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [fatwang2/search1api-mcp](https://github.com/fatwang2/search1api-mcp)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Web search via Search1API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "fatwang2 - search1api-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
