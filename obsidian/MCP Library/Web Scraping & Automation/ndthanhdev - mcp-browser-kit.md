---
type: mcp
category: Web Scraping & Automation
name: ndthanhdev/mcp-browser-kit
repo: ndthanhdev/mcp-browser-kit
official: false
source: https://github.com/ndthanhdev/mcp-browser-kit
tags: [mcp, web-scraping-automation]
---

# ndthanhdev/mcp-browser-kit

> [!info] Small context
> Interact with your local browsers.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [ndthanhdev/mcp-browser-kit](https://github.com/ndthanhdev/mcp-browser-kit)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Interact with your local browsers.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ndthanhdev - mcp-browser-kit": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
