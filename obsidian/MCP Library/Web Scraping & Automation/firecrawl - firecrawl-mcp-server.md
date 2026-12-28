---
type: mcp
category: Web Scraping & Automation
name: firecrawl/firecrawl-mcp-server
repo: firecrawl/firecrawl-mcp-server
official: true
source: https://github.com/firecrawl/firecrawl-mcp-server
tags: [mcp, web-scraping-automation]
---

# firecrawl/firecrawl-mcp-server

> [!info] Small context
> Firecrawl web scraping: search, scrape, crawl, map and extract structured data, with live browser interaction and website change monitoring.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Browser Automation

## What it does
Firecrawl web scraping: search, scrape, crawl, map and extract structured data, with live browser interaction and website change monitoring.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "firecrawl - firecrawl-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
