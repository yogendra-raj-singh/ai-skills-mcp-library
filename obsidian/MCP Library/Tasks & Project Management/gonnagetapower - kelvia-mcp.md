---
type: mcp
category: Tasks & Project Management
name: gonnagetapower/kelvia-mcp
repo: gonnagetapower/kelvia-mcp
official: true
source: https://github.com/gonnagetapower/kelvia-mcp
tags: [mcp, tasks-project-management]
---

# gonnagetapower/kelvia-mcp

> [!info] Small context
> Operate the Kelvia task manager: boards, tasks, sprints, member roles, worklogs and a time-blocking day planner.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [gonnagetapower/kelvia-mcp](https://github.com/gonnagetapower/kelvia-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Product Management

## What it does
Operate the Kelvia task manager: boards, tasks, sprints, member roles, worklogs and a time-blocking day planner.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gonnagetapower - kelvia-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
