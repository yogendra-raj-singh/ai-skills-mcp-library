---
type: mcp
category: Tasks & Project Management
name: dearlordylord/huly-mcp
repo: dearlordylord/huly-mcp
official: false
source: https://github.com/dearlordylord/huly-mcp
tags: [mcp, tasks-project-management]
---

# dearlordylord/huly-mcp

> [!info] Small context
> Huly project management: query issues, create and update tasks, and manage labels and priorities.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [dearlordylord/huly-mcp](https://github.com/dearlordylord/huly-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Huly project management: query issues, create and update tasks, and manage labels and priorities.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dearlordylord - huly-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
