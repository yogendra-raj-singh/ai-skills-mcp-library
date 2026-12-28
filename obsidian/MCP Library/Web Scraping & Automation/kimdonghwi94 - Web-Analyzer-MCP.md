---
type: mcp
category: Web Scraping & Automation
name: kimdonghwi94/Web-Analyzer-MCP
repo: kimdonghwi94/web-analyzer-mcp
official: false
source: https://github.com/kimdonghwi94/web-analyzer-mcp
tags: [mcp, web-scraping-automation]
---

# kimdonghwi94/Web-Analyzer-MCP

> [!info] Small context
> Extract clean web content for RAG and answer questions about web pages.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [kimdonghwi94/Web-Analyzer-MCP](https://github.com/kimdonghwi94/web-analyzer-mcp)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Extract clean web content for RAG and answer questions about web pages.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kimdonghwi94 - web-analyzer-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
