---
type: mcp
category: Web Scraping & Automation
name: Crawlora-org/crawlora-mcp
repo: Crawlora-org/crawlora-mcp
official: false
source: https://github.com/Crawlora-org/crawlora-mcp
tags: [mcp, web-scraping-automation]
---

# Crawlora-org/crawlora-mcp

> [!info] Small context
> Structured public web data as clean JSON across search, maps, commerce, social and finance.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [Crawlora-org/crawlora-mcp](https://github.com/Crawlora-org/crawlora-mcp)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Structured public web data as clean JSON across search, maps, commerce, social and finance.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "crawlora-org - crawlora-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
