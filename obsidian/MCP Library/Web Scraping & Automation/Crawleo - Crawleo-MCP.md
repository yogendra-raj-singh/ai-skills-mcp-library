---
type: mcp
category: Web Scraping & Automation
name: Crawleo/Crawleo-MCP
repo: Crawleo/Crawleo-MCP
official: false
source: https://github.com/Crawleo/Crawleo-MCP
tags: [mcp, web-scraping-automation]
---

# Crawleo/Crawleo-MCP

> [!info] Small context
> Real-time web search and crawling via the Crawleo Search and Crawl API.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [Crawleo/Crawleo-MCP](https://github.com/Crawleo/Crawleo-MCP)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Real-time web search and crawling via the Crawleo Search and Crawl API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "crawleo - crawleo-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
