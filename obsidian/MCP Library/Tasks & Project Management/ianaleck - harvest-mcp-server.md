---
type: mcp
category: Tasks & Project Management
name: ianaleck/harvest-mcp-server
repo: ianaleck/harvest-mcp-server
official: false
source: https://github.com/ianaleck/harvest-mcp-server
tags: [mcp, tasks-project-management]
---

# ianaleck/harvest-mcp-server

> [!info] Small context
> Harvest time tracking via the Harvest API v2: manage time entries, projects, clients and tasks, and generate time reports.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [ianaleck/harvest-mcp-server](https://github.com/ianaleck/harvest-mcp-server)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Harvest time tracking via the Harvest API v2: manage time entries, projects, clients and tasks, and generate time reports.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ianaleck - harvest-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
