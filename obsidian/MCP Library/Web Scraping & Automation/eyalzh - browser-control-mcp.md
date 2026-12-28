---
type: mcp
category: Web Scraping & Automation
name: eyalzh/browser-control-mcp
repo: eyalzh/browser-control-mcp
official: false
source: https://github.com/eyalzh/browser-control-mcp
tags: [mcp, web-scraping-automation]
---

# eyalzh/browser-control-mcp

> [!info] Small context
> Control the user's Firefox browser via a companion extension.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [eyalzh/browser-control-mcp](https://github.com/eyalzh/browser-control-mcp)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Control the user's Firefox browser via a companion extension.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "eyalzh - browser-control-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
