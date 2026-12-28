---
type: mcp
category: Web Scraping & Automation
name: lightpanda-io/browser
repo: lightpanda-io/browser
official: false
source: https://github.com/lightpanda-io/browser
tags: [mcp, web-scraping-automation]
---

# lightpanda-io/browser

> [!info] Small context
> Headless browser for AI and web automation with a built-in MCP server.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [lightpanda-io/browser](https://github.com/lightpanda-io/browser)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Headless browser for AI and web automation with a built-in MCP server.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lightpanda-io - browser": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
