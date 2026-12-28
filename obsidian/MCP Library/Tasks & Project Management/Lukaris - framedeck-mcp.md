---
type: mcp
category: Tasks & Project Management
name: Lukaris/framedeck-mcp
repo: Lukaris/framedeck-mcp
official: false
source: https://github.com/Lukaris/framedeck-mcp
tags: [mcp, tasks-project-management]
---

# Lukaris/framedeck-mcp

> [!info] Small context
> Framedeck Kanban content production for YouTube, Instagram, TikTok and podcast creators: productions, stages, cards, checklists, comments and labels.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [Lukaris/framedeck-mcp](https://github.com/Lukaris/framedeck-mcp)
- **Official / reference server:** —
- **Listed under:** Product Management

## What it does
Framedeck Kanban content production for YouTube, Instagram, TikTok and podcast creators: productions, stages, cards, checklists, comments and labels.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lukaris - framedeck-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
