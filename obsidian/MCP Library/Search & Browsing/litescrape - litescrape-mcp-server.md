---
type: mcp
category: Search & Browsing
name: litescrape/litescrape-mcp-server
repo: litescrape/litescrape-mcp-server
official: true
source: https://github.com/litescrape/litescrape-mcp-server
tags: [mcp, search-browsing]
---

# litescrape/litescrape-mcp-server

> [!info] Small context
> Google Search, Bing, DuckDuckGo, Google Maps, Google AI Mode, AI Overview and Shopping results as JSON.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [litescrape/litescrape-mcp-server](https://github.com/litescrape/litescrape-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Google Search, Bing, DuckDuckGo, Google Maps, Google AI Mode, AI Overview and Shopping results as JSON.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "litescrape - litescrape-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
