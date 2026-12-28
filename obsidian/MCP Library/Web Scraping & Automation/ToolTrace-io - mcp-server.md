---
type: mcp
category: Web Scraping & Automation
name: ToolTrace-io/mcp-server
repo: ToolTrace-io/mcp-server
official: true
source: https://github.com/ToolTrace-io/mcp-server
tags: [mcp, web-scraping-automation]
---

# ToolTrace-io/mcp-server

> [!info] Small context
> Web page data: scrape to Markdown, extract metadata, links and JSON-LD, audit on-page SEO, detect tech stacks and validate XML sitemaps.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [ToolTrace-io/mcp-server](https://github.com/ToolTrace-io/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Web page data: scrape to Markdown, extract metadata, links and JSON-LD, audit on-page SEO, detect tech stacks and validate XML sitemaps.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tooltrace-io - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
