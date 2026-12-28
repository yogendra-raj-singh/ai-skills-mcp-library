---
type: mcp
category: Web Scraping & Automation
name: scrapfly/scrapfly-mcp
repo: scrapfly/scrapfly-mcp
official: true
source: https://github.com/scrapfly/scrapfly-mcp
tags: [mcp, web-scraping-automation]
---

# scrapfly/scrapfly-mcp

> [!info] Small context
> Scrapfly web scraping: fetch pages to Markdown or JSON with JavaScript rendering and proxies, take screenshots, extract structured data and drive a cloud browser.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [scrapfly/scrapfly-mcp](https://github.com/scrapfly/scrapfly-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Scrapfly web scraping: fetch pages to Markdown or JSON with JavaScript rendering and proxies, take screenshots, extract structured data and drive a cloud browser.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "scrapfly - scrapfly-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
