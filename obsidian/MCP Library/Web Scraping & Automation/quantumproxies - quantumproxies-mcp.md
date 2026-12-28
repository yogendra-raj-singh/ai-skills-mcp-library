---
type: mcp
category: Web Scraping & Automation
name: quantumproxies/quantumproxies-mcp
repo: quantumproxies/quantumproxies-mcp
official: true
source: https://github.com/quantumproxies/quantumproxies-mcp
tags: [mcp, web-scraping-automation]
---

# quantumproxies/quantumproxies-mcp

> [!info] Small context
> Residential-proxy web access: scrape pages to Markdown, SERP search, site mapping and crawling, ready-made collectors, and proxy endpoints from your plans.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [quantumproxies/quantumproxies-mcp](https://github.com/quantumproxies/quantumproxies-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Residential-proxy web access: scrape pages to Markdown, SERP search, site mapping and crawling, ready-made collectors, and proxy endpoints from your plans.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "quantumproxies - quantumproxies-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
