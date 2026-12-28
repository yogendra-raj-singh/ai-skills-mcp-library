---
type: mcp
category: Web Scraping & Automation
name: fouradata/mcp
repo: fouradata/mcp
official: true
source: https://github.com/fouradata/mcp
tags: [mcp, web-scraping-automation]
---

# fouradata/mcp

> [!info] Small context
> Web scraping that escalates from direct fetch to rotating proxy to full browser, solving anti-bot challenges and reporting which step worked and its cost.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [fouradata/mcp](https://github.com/fouradata/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Web scraping that escalates from direct fetch to rotating proxy to full browser, solving anti-bot challenges and reporting which step worked and its cost.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "fouradata - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
