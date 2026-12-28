---
type: mcp
category: Web Scraping & Automation
name: unblockingapi/mcp
repo: unblockingapi/mcp
official: true
source: https://github.com/unblockingapi/mcp
tags: [mcp, web-scraping-automation]
---

# unblockingapi/mcp

> [!info] Small context
> Fetch bot-protected and JavaScript-heavy pages, choosing plain HTTP or a real browser per site, and parse supported pages into JSON with published templates. Runs locally via npx or hosted at mcp.unblockingapi.com.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [unblockingapi/mcp](https://github.com/unblockingapi/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Fetch bot-protected and JavaScript-heavy pages, choosing plain HTTP or a real browser per site, and parse supported pages into JSON with published templates. Runs locally via npx or hosted at mcp.unblockingapi.com.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "unblockingapi - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
