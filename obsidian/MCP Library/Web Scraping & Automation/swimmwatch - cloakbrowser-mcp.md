---
type: mcp
category: Web Scraping & Automation
name: swimmwatch/cloakbrowser-mcp
repo: swimmwatch/cloakbrowser-mcp
official: false
source: https://github.com/swimmwatch/cloakbrowser-mcp
tags: [mcp, web-scraping-automation]
---

# swimmwatch/cloakbrowser-mcp

> [!info] Small context
> Playwright MCP-compatible browser automation using CloakBrowser Chromium.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [swimmwatch/cloakbrowser-mcp](https://github.com/swimmwatch/cloakbrowser-mcp)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Playwright MCP-compatible browser automation using CloakBrowser Chromium.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "swimmwatch - cloakbrowser-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
