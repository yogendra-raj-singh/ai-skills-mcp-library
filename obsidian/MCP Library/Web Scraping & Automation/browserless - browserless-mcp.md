---
type: mcp
category: Web Scraping & Automation
name: browserless/browserless-mcp
repo: browserless/browserless-mcp
official: true
source: https://github.com/browserless/browserless-mcp
tags: [mcp, web-scraping-automation]
---

# browserless/browserless-mcp

> [!info] Small context
> Headless browser automation and web scraping via the Browserless smart scraper API.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [browserless/browserless-mcp](https://github.com/browserless/browserless-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Browser Automation

## What it does
Headless browser automation and web scraping via the Browserless smart scraper API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "browserless - browserless-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
