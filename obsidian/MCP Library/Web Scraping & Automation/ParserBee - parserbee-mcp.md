---
type: mcp
category: Web Scraping & Automation
name: ParserBee/parserbee-mcp
repo: ParserBee/parserbee-mcp
official: true
source: https://github.com/ParserBee/parserbee-mcp
tags: [mcp, web-scraping-automation]
---

# ParserBee/parserbee-mcp

> [!info] Small context
> Extract structured data from invoices, receipts, purchase orders, bank statements and other documents with ParserBee Parser Templates, returned as JSON.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [ParserBee/parserbee-mcp](https://github.com/ParserBee/parserbee-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Extract structured data from invoices, receipts, purchase orders, bank statements and other documents with ParserBee Parser Templates, returned as JSON.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "parserbee - parserbee-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
