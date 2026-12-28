---
type: mcp
category: Tasks & Project Management
name: Developyn/laver-mcp
repo: Developyn/laver-mcp
official: false
source: https://github.com/Developyn/laver-mcp
tags: [mcp, tasks-project-management]
---

# Developyn/laver-mcp

> [!info] Small context
> Laver project management: kanban boards, sprints, tickets, comments, attachments and a team wiki, with versioned writes to prevent concurrent overwrites.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [Developyn/laver-mcp](https://github.com/Developyn/laver-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Laver project management: kanban boards, sprints, tickets, comments, attachments and a team wiki, with versioned writes to prevent concurrent overwrites.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "developyn - laver-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
