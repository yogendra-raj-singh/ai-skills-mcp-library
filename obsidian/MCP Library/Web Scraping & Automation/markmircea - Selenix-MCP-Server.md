---
type: mcp
category: Web Scraping & Automation
name: markmircea/Selenix-MCP-Server
repo: markmircea/Selenix-MCP-Server
official: false
source: https://github.com/markmircea/Selenix-MCP-Server
tags: [mcp, web-scraping-automation]
---

# markmircea/Selenix-MCP-Server

> [!info] Small context
> Create, run, debug and manage Selenix browser automation tests through natural language.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [markmircea/Selenix-MCP-Server](https://github.com/markmircea/Selenix-MCP-Server)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Create, run, debug and manage Selenix browser automation tests through natural language.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "markmircea - selenix-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
