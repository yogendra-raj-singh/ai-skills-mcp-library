---
type: mcp
category: Web Scraping & Automation
name: executeautomation/playwright-mcp-server
repo: executeautomation/mcp-playwright
official: false
source: https://github.com/executeautomation/mcp-playwright
tags: [mcp, web-scraping-automation]
---

# executeautomation/playwright-mcp-server

> [!info] Small context
> Browser automation and web scraping using Playwright.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [executeautomation/playwright-mcp-server](https://github.com/executeautomation/mcp-playwright)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Browser automation and web scraping using Playwright.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "executeautomation - playwright-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
