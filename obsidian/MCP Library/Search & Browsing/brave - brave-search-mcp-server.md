---
type: mcp
category: Search & Browsing
name: brave/brave-search-mcp-server
repo: brave/brave-search-mcp-server
official: false
source: https://github.com/brave/brave-search-mcp-server
tags: [mcp, search-browsing]
---

# brave/brave-search-mcp-server

> [!info] Small context
> Web search using Brave's Search API.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Web search using Brave's Search API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "brave - brave-search-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
