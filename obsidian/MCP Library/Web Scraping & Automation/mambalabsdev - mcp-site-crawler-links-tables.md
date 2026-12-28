---
type: mcp
category: Web Scraping & Automation
name: mambalabsdev/mcp-site-crawler-links-tables
repo: mambalabsdev/mcp-site-crawler-links-tables
official: false
source: https://github.com/mambalabsdev/mcp-site-crawler-links-tables
tags: [mcp, web-scraping-automation]
---

# mambalabsdev/mcp-site-crawler-links-tables

> [!info] Small context
> Crawl a website for links, file download links, HTML tables as rows, and lists, with no AI

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [mambalabsdev/mcp-site-crawler-links-tables](https://github.com/mambalabsdev/mcp-site-crawler-links-tables)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Crawl a website for links, file download links, HTML tables as rows, and lists, with no AI

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mambalabsdev - mcp-site-crawler-links-tables": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
