---
type: mcp
category: Tasks & Project Management
name: universalamateur/reclaim-mcp-server
repo: universalamateur/reclaim-mcp-server
official: false
source: https://github.com/universalamateur/reclaim-mcp-server
tags: [mcp, tasks-project-management]
---

# universalamateur/reclaim-mcp-server

> [!info] Small context
> Reclaim.ai calendar integration for tasks, habits, focus time, scheduling links and productivity analytics.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [universalamateur/reclaim-mcp-server](https://github.com/universalamateur/reclaim-mcp-server)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Reclaim.ai calendar integration for tasks, habits, focus time, scheduling links and productivity analytics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "universalamateur - reclaim-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
