---
type: mcp
category: Web Scraping & Automation
name: BB-fat/browser-use-rs
repo: BB-fat/browser-use-rs
official: false
source: https://github.com/BB-fat/browser-use-rs
tags: [mcp, web-scraping-automation]
---

# BB-fat/browser-use-rs

> [!info] Small context
> Lightweight browser automation with zero dependencies.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [BB-fat/browser-use-rs](https://github.com/BB-fat/browser-use-rs)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Lightweight browser automation with zero dependencies.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bb-fat - browser-use-rs": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
