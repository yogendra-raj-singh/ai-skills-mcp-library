---
type: mcp
category: Tasks & Project Management
name: starecz/karea-mcp
repo: starecz/karea-mcp
official: false
source: https://github.com/starecz/karea-mcp
tags: [mcp, tasks-project-management]
---

# starecz/karea-mcp

> [!info] Small context
> Karea task manager for developers: create, edit, close, recap and link dev tasks, with per-task open questions, attached resources and Jira links.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [starecz/karea-mcp](https://github.com/starecz/karea-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Karea task manager for developers: create, edit, close, recap and link dev tasks, with per-task open questions, attached resources and Jira links.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "starecz - karea-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
