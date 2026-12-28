---
type: mcp
category: Productivity & Office
name: giuseppe-coco/Google-Workspace-MCP-Server
repo: giuseppe-coco/Google-Workspace-MCP-Server
official: false
source: https://github.com/giuseppe-coco/Google-Workspace-MCP-Server
tags: [mcp, productivity-office]
---

# giuseppe-coco/Google-Workspace-MCP-Server

> [!info] Small context
> Interact with Google Calendar, Gmail, Drive and other Google Workspace apps.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [giuseppe-coco/Google-Workspace-MCP-Server](https://github.com/giuseppe-coco/Google-Workspace-MCP-Server)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Interact with Google Calendar, Gmail, Drive and other Google Workspace apps.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "giuseppe-coco - google-workspace-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
