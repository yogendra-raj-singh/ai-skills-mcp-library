---
type: mcp
category: Tasks & Project Management
name: yuvalsuede/claudia
repo: yuvalsuede/claudia
official: false
source: https://github.com/yuvalsuede/claudia
tags: [mcp, tasks-project-management]
---

# yuvalsuede/claudia

> [!info] Small context
> Task management for Claude agents: hierarchical tasks, dependencies, sprints, acceptance criteria and multi-agent coordination.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [yuvalsuede/claudia](https://github.com/yuvalsuede/claudia)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Task management for Claude agents: hierarchical tasks, dependencies, sprints, acceptance criteria and multi-agent coordination.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "yuvalsuede - claudia": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
