---
type: mcp
category: Web Scraping & Automation
name: browsermcp/mcp
repo: browsermcp/mcp
official: false
source: https://github.com/browsermcp/mcp
tags: [mcp, web-scraping-automation]
---

# browsermcp/mcp

> [!info] Small context
> Automate your local Chrome browser.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [browsermcp/mcp](https://github.com/browsermcp/mcp)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Automate your local Chrome browser.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "browsermcp - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
