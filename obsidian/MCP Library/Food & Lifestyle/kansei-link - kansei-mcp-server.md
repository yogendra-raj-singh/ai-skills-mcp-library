---
type: mcp
category: Food & Lifestyle
name: kansei-link/kansei-mcp-server
repo: kansei-link/kansei-mcp-server
official: false
source: https://github.com/kansei-link/kansei-mcp-server
tags: [mcp, food-lifestyle]
---

# kansei-link/kansei-mcp-server

> [!info] Small context
> Local-first navigator with verified data on SaaS services and workflow recipes.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [kansei-link/kansei-mcp-server](https://github.com/kansei-link/kansei-mcp-server)
- **Official / reference server:** —
- **Listed under:** Aggregators

## What it does
Local-first navigator with verified data on SaaS services and workflow recipes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kansei-link - kansei-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
