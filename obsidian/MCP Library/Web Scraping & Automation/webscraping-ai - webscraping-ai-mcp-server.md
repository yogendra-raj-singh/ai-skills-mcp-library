---
type: mcp
category: Web Scraping & Automation
name: webscraping-ai/webscraping-ai-mcp-server
repo: webscraping-ai/webscraping-ai-mcp-server
official: true
source: https://github.com/webscraping-ai/webscraping-ai-mcp-server
tags: [mcp, web-scraping-automation]
---

# webscraping-ai/webscraping-ai-mcp-server

> [!info] Small context
> Web data extraction and scraping via WebScraping.ai.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [webscraping-ai/webscraping-ai-mcp-server](https://github.com/webscraping-ai/webscraping-ai-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Web data extraction and scraping via WebScraping.ai.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "webscraping-ai - webscraping-ai-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
