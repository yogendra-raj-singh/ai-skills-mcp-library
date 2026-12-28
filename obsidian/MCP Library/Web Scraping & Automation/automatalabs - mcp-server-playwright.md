---
type: mcp
category: Web Scraping & Automation
name: automatalabs/mcp-server-playwright
repo: Automata-Labs-team/MCP-Server-Playwright
official: false
source: https://github.com/Automata-Labs-team/MCP-Server-Playwright
tags: [mcp, web-scraping-automation]
---

# automatalabs/mcp-server-playwright

> [!info] Small context
> Browser automation using Playwright.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [automatalabs/mcp-server-playwright](https://github.com/Automata-Labs-team/MCP-Server-Playwright)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Browser automation using Playwright.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "automatalabs - mcp-server-playwright": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
