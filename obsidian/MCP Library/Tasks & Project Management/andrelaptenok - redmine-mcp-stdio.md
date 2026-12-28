---
type: mcp
category: Tasks & Project Management
name: andrelaptenok/redmine-mcp-stdio
repo: andrelaptenok/redmine-mcp-stdio
official: false
source: https://github.com/andrelaptenok/redmine-mcp-stdio
tags: [mcp, tasks-project-management]
---

# andrelaptenok/redmine-mcp-stdio

> [!info] Small context
> Search, read, create and update Redmine issues, projects and time entries, including journals, attachments, comments and time tracking.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [andrelaptenok/redmine-mcp-stdio](https://github.com/andrelaptenok/redmine-mcp-stdio)
- **Official / reference server:** —
- **Listed under:** Product Management

## What it does
Search, read, create and update Redmine issues, projects and time entries, including journals, attachments, comments and time tracking.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "andrelaptenok - redmine-mcp-stdio": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
