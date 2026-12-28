---
type: mcp
category: Social Media & News
name: HagaiHen/facebook-mcp-server
repo: HagaiHen/facebook-mcp-server
official: false
source: https://github.com/HagaiHen/facebook-mcp-server
tags: [mcp, social-media-news]
---

# HagaiHen/facebook-mcp-server

> [!info] Small context
> Manage Facebook Page posts, comments and engagement metrics through the Graph API.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [HagaiHen/facebook-mcp-server](https://github.com/HagaiHen/facebook-mcp-server)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Manage Facebook Page posts, comments and engagement metrics through the Graph API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hagaihen - facebook-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
