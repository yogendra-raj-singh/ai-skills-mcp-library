---
type: mcp
category: Web Scraping & Automation
name: alex-on-ai/WebReaper
repo: alex-on-ai/WebReaper
official: false
source: https://github.com/alex-on-ai/WebReaper
tags: [mcp, web-scraping-automation]
---

# alex-on-ai/WebReaper

> [!info] Small context
> Web scraper that returns clean Markdown, distributed as a single binary.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [alex-on-ai/WebReaper](https://github.com/alex-on-ai/WebReaper)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Web scraper that returns clean Markdown, distributed as a single binary.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alex-on-ai - webreaper": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
