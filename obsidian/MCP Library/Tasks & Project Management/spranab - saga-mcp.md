---
type: mcp
category: Tasks & Project Management
name: spranab/saga-mcp
repo: spranab/saga-mcp
official: false
source: https://github.com/spranab/saga-mcp
tags: [mcp, tasks-project-management]
---

# spranab/saga-mcp

> [!info] Small context
> Jira-like SQLite project tracker: projects, epics, tasks and subtasks, dependencies with auto-blocking, threaded comments, templates and activity logs.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [spranab/saga-mcp](https://github.com/spranab/saga-mcp)
- **Official / reference server:** —
- **Listed under:** Product Management

## What it does
Jira-like SQLite project tracker: projects, epics, tasks and subtasks, dependencies with auto-blocking, threaded comments, templates and activity logs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "spranab - saga-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
