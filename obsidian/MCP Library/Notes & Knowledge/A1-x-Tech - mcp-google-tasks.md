---
type: mcp
category: Notes & Knowledge
name: A1-x-Tech/mcp-google-tasks
repo: A1-x-Tech/mcp-google-tasks
official: false
source: https://github.com/A1-x-Tech/mcp-google-tasks
tags: [mcp, notes-knowledge]
---

# A1-x-Tech/mcp-google-tasks

> [!info] Small context
> Google Tasks API: manage task lists, and create and organize tasks with due dates, notes and subtasks.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [A1-x-Tech/mcp-google-tasks](https://github.com/A1-x-Tech/mcp-google-tasks)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Google Tasks API: manage task lists, and create and organize tasks with due dates, notes and subtasks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "a1-x-tech - mcp-google-tasks": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
