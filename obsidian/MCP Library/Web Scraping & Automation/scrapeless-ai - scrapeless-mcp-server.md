---
type: mcp
category: Web Scraping & Automation
name: scrapeless-ai/scrapeless-mcp-server
repo: scrapeless-ai/scrapeless-mcp-server
official: false
source: https://github.com/scrapeless-ai/scrapeless-mcp-server
tags: [mcp, web-scraping-automation]
---

# scrapeless-ai/scrapeless-mcp-server

> [!info] Small context
> Web search via the Scrapeless Google SERP API.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [scrapeless-ai/scrapeless-mcp-server](https://github.com/scrapeless-ai/scrapeless-mcp-server)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Web search via the Scrapeless Google SERP API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "scrapeless-ai - scrapeless-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
