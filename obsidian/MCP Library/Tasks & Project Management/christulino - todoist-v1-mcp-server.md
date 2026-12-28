---
type: mcp
category: Tasks & Project Management
name: christulino/todoist-v1-mcp-server
repo: christulino/todoist-v1-mcp-server
official: false
source: https://github.com/christulino/todoist-v1-mcp-server
tags: [mcp, tasks-project-management]
---

# christulino/todoist-v1-mcp-server

> [!info] Small context
> Manage Todoist tasks, projects, sections and labels via the unified API v1.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [christulino/todoist-v1-mcp-server](https://github.com/christulino/todoist-v1-mcp-server)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Manage Todoist tasks, projects, sections and labels via the unified API v1.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "christulino - todoist-v1-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
