---
type: mcp
category: Tasks & Project Management
name: backloghq/backlog
repo: backloghq/backlog
official: false
source: https://github.com/backloghq/backlog
tags: [mcp, tasks-project-management]
---

# backloghq/backlog

> [!info] Small context
> Persistent, cross-session task management for Claude Code with agent coordination, event-sourced storage and per-project isolation.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [backloghq/backlog](https://github.com/backloghq/backlog)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Persistent, cross-session task management for Claude Code with agent coordination, event-sourced storage and per-project isolation.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "backloghq - backlog": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
