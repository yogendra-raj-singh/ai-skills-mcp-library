---
type: mcp
category: Food & Lifestyle
name: site-shot/site-shot-mcp
repo: site-shot/site-shot-mcp
official: false
source: https://github.com/site-shot/site-shot-mcp
tags: [mcp, food-lifestyle]
---

# site-shot/site-shot-mcp

> [!info] Small context
> Website screenshots via Chromium with full-page capture, country-specific proxies and automatic ad and cookie-banner removal.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [site-shot/site-shot-mcp](https://github.com/site-shot/site-shot-mcp)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Website screenshots via Chromium with full-page capture, country-specific proxies and automatic ad and cookie-banner removal.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "site-shot - site-shot-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
