---
type: mcp
category: Weather & Environment
name: serpapi/serpapi-mcp
repo: serpapi/serpapi-mcp
official: false
source: https://github.com/serpapi/serpapi-mcp
tags: [mcp, weather-environment]
---

# serpapi/serpapi-mcp

> [!info] Small context
> Search results from Google, Bing, Yahoo, DuckDuckGo, YouTube, eBay and more via SerpApi, plus real-time weather and stock market data.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [serpapi/serpapi-mcp](https://github.com/serpapi/serpapi-mcp)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search results from Google, Bing, Yahoo, DuckDuckGo, YouTube, eBay and more via SerpApi, plus real-time weather and stock market data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "serpapi - serpapi-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
