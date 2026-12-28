---
type: mcp
category: Tasks & Project Management
name: bzdOS/hubd
repo: bzdOS/hubd
official: false
source: https://github.com/bzdOS/hubd
tags: [mcp, tasks-project-management]
---

# bzdOS/hubd

> [!info] Small context
> Files-first project hub for humans and AI agents: shared journal, cross-project tasks, agent queues and a read-only kanban.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [bzdOS/hubd](https://github.com/bzdOS/hubd)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Files-first project hub for humans and AI agents: shared journal, cross-project tasks, agent queues and a read-only kanban.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bzdos - hubd": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
