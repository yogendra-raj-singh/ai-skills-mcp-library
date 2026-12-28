---
type: mcp
category: Search & Browsing
name: searchcraft-inc/searchcraft-mcp-server
repo: searchcraft-inc/searchcraft-mcp-server
official: true
source: https://github.com/searchcraft-inc/searchcraft-mcp-server
tags: [mcp, search-browsing]
---

# searchcraft-inc/searchcraft-mcp-server

> [!info] Small context
> Manage Searchcraft clusters, create search indexes, generate an index from a data file and import data from a feed or local JSON file.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [searchcraft-inc/searchcraft-mcp-server](https://github.com/searchcraft-inc/searchcraft-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Manage Searchcraft clusters, create search indexes, generate an index from a data file and import data from a feed or local JSON file.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "searchcraft-inc - searchcraft-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
