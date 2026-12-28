---
type: mcp
category: Web Scraping & Automation
name: mambalabsdev/mcp-youtube-shorts-scraper
repo: mambalabsdev/mcp-youtube-shorts-scraper
official: false
source: https://github.com/mambalabsdev/mcp-youtube-shorts-scraper
tags: [mcp, web-scraping-automation]
---

# mambalabsdev/mcp-youtube-shorts-scraper

> [!info] Small context
> YouTube Shorts with exact views, likes, comments, and publish dates.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [mambalabsdev/mcp-youtube-shorts-scraper](https://github.com/mambalabsdev/mcp-youtube-shorts-scraper)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
YouTube Shorts with exact views, likes, comments, and publish dates.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mambalabsdev - mcp-youtube-shorts-scraper": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
