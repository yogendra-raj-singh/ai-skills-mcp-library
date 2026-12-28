---
type: mcp
category: Tasks & Project Management
name: bivex/kanboard-mcp
repo: bivex/kanboard-mcp
official: false
source: https://github.com/bivex/kanboard-mcp
tags: [mcp, tasks-project-management]
---

# bivex/kanboard-mcp

> [!info] Small context
> Manage Kanboard projects, tasks and users through natural language translated into Kanboard API calls.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [bivex/kanboard-mcp](https://github.com/bivex/kanboard-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Manage Kanboard projects, tasks and users through natural language translated into Kanboard API calls.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bivex - kanboard-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
