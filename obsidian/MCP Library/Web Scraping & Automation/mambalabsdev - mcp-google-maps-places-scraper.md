---
type: mcp
category: Web Scraping & Automation
name: mambalabsdev/mcp-google-maps-places-scraper
repo: mambalabsdev/mcp-google-maps-places-scraper
official: false
source: https://github.com/mambalabsdev/mcp-google-maps-places-scraper
tags: [mcp, web-scraping-automation]
---

# mambalabsdev/mcp-google-maps-places-scraper

> [!info] Small context
> Search Google Maps and get one row per place: phone, website, address, rating, and hours.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [mambalabsdev/mcp-google-maps-places-scraper](https://github.com/mambalabsdev/mcp-google-maps-places-scraper)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search Google Maps and get one row per place: phone, website, address, rating, and hours.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mambalabsdev - mcp-google-maps-places-scraper": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
