---
type: mcp
category: Web Scraping & Automation
name: serkan-ozal/driflyte-mcp-server
repo: serkan-ozal/driflyte-mcp-server
official: true
source: https://github.com/serkan-ozal/driflyte-mcp-server
tags: [mcp, web-scraping-automation]
---

# serkan-ozal/driflyte-mcp-server

> [!info] Small context
> Query and retrieve topic-specific knowledge from recursively crawled and indexed web pages via Driflyte.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [serkan-ozal/driflyte-mcp-server](https://github.com/serkan-ozal/driflyte-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Query and retrieve topic-specific knowledge from recursively crawled and indexed web pages via Driflyte.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "serkan-ozal - driflyte-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
