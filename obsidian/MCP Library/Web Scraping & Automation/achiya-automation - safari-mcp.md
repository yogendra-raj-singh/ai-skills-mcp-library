---
type: mcp
category: Web Scraping & Automation
name: achiya-automation/safari-mcp
repo: achiya-automation/safari-mcp
official: false
source: https://github.com/achiya-automation/safari-mcp
tags: [mcp, web-scraping-automation]
---

# achiya-automation/safari-mcp

> [!info] Small context
> Native Safari browser automation without a Chrome dependency.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [achiya-automation/safari-mcp](https://github.com/achiya-automation/safari-mcp)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Native Safari browser automation without a Chrome dependency.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "achiya-automation - safari-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
