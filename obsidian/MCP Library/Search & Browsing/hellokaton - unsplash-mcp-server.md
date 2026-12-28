---
type: mcp
category: Search & Browsing
name: hellokaton/unsplash-mcp-server
repo: hellokaton/unsplash-mcp-server
official: false
source: https://github.com/hellokaton/unsplash-mcp-server
tags: [mcp, search-browsing]
---

# hellokaton/unsplash-mcp-server

> [!info] Small context
> Unsplash image search.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [hellokaton/unsplash-mcp-server](https://github.com/hellokaton/unsplash-mcp-server)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Unsplash image search.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hellokaton - unsplash-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
