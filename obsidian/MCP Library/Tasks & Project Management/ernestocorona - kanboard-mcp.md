---
type: mcp
category: Tasks & Project Management
name: ernestocorona/kanboard-mcp
repo: ErnestoCorona/kanboard-mcp
official: false
source: https://github.com/ErnestoCorona/kanboard-mcp
tags: [mcp, tasks-project-management]
---

# ernestocorona/kanboard-mcp

> [!info] Small context
> Kanboard integration with multi-project routing via a YAML config file.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [ernestocorona/kanboard-mcp](https://github.com/ErnestoCorona/kanboard-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Kanboard integration with multi-project routing via a YAML config file.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ernestocorona - kanboard-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
