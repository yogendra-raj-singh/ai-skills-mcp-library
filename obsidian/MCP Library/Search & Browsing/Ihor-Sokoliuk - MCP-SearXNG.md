---
type: mcp
category: Search & Browsing
name: Ihor-Sokoliuk/MCP-SearXNG
repo: ihor-sokoliuk/mcp-searxng
official: false
source: https://github.com/ihor-sokoliuk/mcp-searxng
tags: [mcp, search-browsing]
---

# Ihor-Sokoliuk/MCP-SearXNG

> [!info] Small context
> Web search via SearXNG.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [Ihor-Sokoliuk/MCP-SearXNG](https://github.com/ihor-sokoliuk/mcp-searxng)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Web search via SearXNG.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ihor-sokoliuk - mcp-searxng": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
