---
type: mcp
category: Tasks & Project Management
name: agrath/Trello-Desktop-MCP
repo: agrath/Trello-Desktop-MCP
official: false
source: https://github.com/agrath/Trello-Desktop-MCP
tags: [mcp, tasks-project-management]
---

# agrath/Trello-Desktop-MCP

> [!info] Small context
> Trello integration: boards, cards, lists, labels, checklists, attachments (including images), members, custom fields and search, with a read-only mode.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [agrath/Trello-Desktop-MCP](https://github.com/agrath/Trello-Desktop-MCP)
- **Official / reference server:** —
- **Listed under:** Product Management

## What it does
Trello integration: boards, cards, lists, labels, checklists, attachments (including images), members, custom fields and search, with a read-only mode.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "agrath - trello-desktop-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
