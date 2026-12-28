---
type: mcp
category: Web Scraping & Automation
name: quantumproxies/quanticdata-mcp-server
repo: quantumproxies/quanticdata-mcp-server
official: true
source: https://github.com/quantumproxies/quanticdata-mcp-server
tags: [mcp, web-scraping-automation]
---

# quantumproxies/quanticdata-mcp-server

> [!info] Small context
> Web data via residential proxies: page scraping to Markdown, SERP search, site crawl and map, ready-made collectors and datasets from plain-language prompts.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [quantumproxies/quanticdata-mcp-server](https://github.com/quantumproxies/quanticdata-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Web data via residential proxies: page scraping to Markdown, SERP search, site crawl and map, ready-made collectors and datasets from plain-language prompts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "quantumproxies - quanticdata-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
