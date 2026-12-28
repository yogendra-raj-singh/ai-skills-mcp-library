---
type: mcp
category: Web Scraping & Automation
name: lachy3433/contextfetch-mcp
repo: lachy3433/contextfetch-mcp
official: true
source: https://github.com/lachy3433/contextfetch-mcp
tags: [mcp, web-scraping-automation]
---

# lachy3433/contextfetch-mcp

> [!info] Small context
> Web search and page contents as LLM-ready Markdown, pruned to the passages relevant to the query, plus cited answers, research, crawl and site maps. Keyless free tier.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [lachy3433/contextfetch-mcp](https://github.com/lachy3433/contextfetch-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Web search and page contents as LLM-ready Markdown, pruned to the passages relevant to the query, plus cited answers, research, crawl and site maps. Keyless free tier.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lachy3433 - contextfetch-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
