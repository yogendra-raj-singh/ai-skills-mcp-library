---
type: mcp
category: Education & Reference
name: admin978/canvas-mcp
repo: admin978/canvas-mcp
official: false
source: https://github.com/admin978/canvas-mcp
tags: [mcp, education-reference]
---

# admin978/canvas-mcp

> [!info] Small context
> Local-first Canvas LMS access: courses, assignments, modules, announcements, grades, planner items, upcoming events, to-dos and bulk file download.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [admin978/canvas-mcp](https://github.com/admin978/canvas-mcp)
- **Official / reference server:** —
- **Listed under:** Education

## What it does
Local-first Canvas LMS access: courses, assignments, modules, announcements, grades, planner items, upcoming events, to-dos and bulk file download.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "admin978 - canvas-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
