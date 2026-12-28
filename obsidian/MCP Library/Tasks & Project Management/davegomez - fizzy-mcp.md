---
type: mcp
category: Tasks & Project Management
name: davegomez/fizzy-mcp
repo: davegomez/fizzy-mcp
official: false
source: https://github.com/davegomez/fizzy-mcp
tags: [mcp, tasks-project-management]
---

# davegomez/fizzy-mcp

> [!info] Small context
> Fizzy kanban task management: boards, cards, comments and checklists.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [davegomez/fizzy-mcp](https://github.com/davegomez/fizzy-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Fizzy kanban task management: boards, cards, comments and checklists.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "davegomez - fizzy-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
