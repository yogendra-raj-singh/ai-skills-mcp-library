---
type: mcp
category: Tasks & Project Management
name: louis030195/toggl-mcp
repo: louis030195/toggl-mcp
official: false
source: https://github.com/louis030195/toggl-mcp
tags: [mcp, tasks-project-management]
---

# louis030195/toggl-mcp

> [!info] Small context
> Toggl Track time tracking: start and stop timers, manage time entries, track project time and get today's summary.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [louis030195/toggl-mcp](https://github.com/louis030195/toggl-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Toggl Track time tracking: start and stop timers, manage time entries, track project time and get today's summary.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "louis030195 - toggl-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
