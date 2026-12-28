---
type: mcp
category: Search & Browsing
name: zhsama/duckduckgo-mcp-server
repo: zhsama/duckduckgo-mpc-server
official: false
source: https://github.com/zhsama/duckduckgo-mpc-server/
tags: [mcp, search-browsing]
---

# zhsama/duckduckgo-mcp-server

> [!info] Small context
> Web search via DuckDuckGo.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [zhsama/duckduckgo-mcp-server](https://github.com/zhsama/duckduckgo-mpc-server/)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Web search via DuckDuckGo.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "zhsama - duckduckgo-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
