---
type: mcp
category: Tasks & Project Management
name: rillsoft/rillsoft-project-mcp
repo: rillsoft/rillsoft-project-mcp
official: true
source: https://github.com/rillsoft/rillsoft-project-mcp
tags: [mcp, tasks-project-management]
---

# rillsoft/rillsoft-project-mcp

> [!info] Small context
> MCP server built into Rillsoft Project 10 for multi-project resource planning (local, Windows).

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [rillsoft/rillsoft-project-mcp](https://github.com/rillsoft/rillsoft-project-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
MCP server built into Rillsoft Project 10 for multi-project resource planning (local, Windows).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rillsoft - rillsoft-project-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
