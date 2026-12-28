---
type: mcp
category: Web Scraping & Automation
name: agent-infra/mcp-server-browser
repo: bytedance/UI-TARS-desktop
official: false
source: https://github.com/bytedance/UI-TARS-desktop/tree/main/packages/agent-infra/mcp-servers/browser
tags: [mcp, web-scraping-automation]
---

# agent-infra/mcp-server-browser

> [!info] Small context
> Browser automation using Puppeteer, supporting local and remote browser connections.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [agent-infra/mcp-server-browser](https://github.com/bytedance/UI-TARS-desktop/tree/main/packages/agent-infra/mcp-servers/browser)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Browser automation using Puppeteer, supporting local and remote browser connections.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "agent-infra - mcp-server-browser": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
