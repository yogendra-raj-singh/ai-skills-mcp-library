---
type: mcp
category: Tasks & Project Management
name: khaoss85/mcp-orchestro
repo: khaoss85/mcp-orchestro
official: false
source: https://github.com/khaoss85/mcp-orchestro
tags: [mcp, tasks-project-management]
---

# khaoss85/mcp-orchestro

> [!info] Small context
> Task management for Claude Code with a visual Kanban board and orchestration for product teams and developers.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [khaoss85/mcp-orchestro](https://github.com/khaoss85/mcp-orchestro)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Task management for Claude Code with a visual Kanban board and orchestration for product teams and developers.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "khaoss85 - mcp-orchestro": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
