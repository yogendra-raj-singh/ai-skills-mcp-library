---
type: mcp
category: Web Scraping & Automation
name: imprvhub/mcp-browser-agent
repo: imprvhub/mcp-browser-agent
official: false
source: https://github.com/imprvhub/mcp-browser-agent
tags: [mcp, web-scraping-automation]
---

# imprvhub/mcp-browser-agent

> [!info] Small context
> Autonomous browser automation.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [imprvhub/mcp-browser-agent](https://github.com/imprvhub/mcp-browser-agent)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Autonomous browser automation.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "imprvhub - mcp-browser-agent": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
