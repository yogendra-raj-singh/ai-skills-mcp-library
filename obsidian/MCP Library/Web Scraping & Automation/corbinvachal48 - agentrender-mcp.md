---
type: mcp
category: Web Scraping & Automation
name: corbinvachal48/agentrender-mcp
repo: corbinvachal48/agentrender-mcp
official: false
source: https://github.com/corbinvachal48/agentrender-mcp
tags: [mcp, web-scraping-automation]
---

# corbinvachal48/agentrender-mcp

> [!info] Small context
> Convert URLs into screenshots, PDFs or structured extracts.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [corbinvachal48/agentrender-mcp](https://github.com/corbinvachal48/agentrender-mcp)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Convert URLs into screenshots, PDFs or structured extracts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "corbinvachal48 - agentrender-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
