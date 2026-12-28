---
type: mcp
category: Tasks & Project Management
name: negoro26/mcp-taiga
repo: negoro26/mcp-taiga
official: false
source: https://github.com/negoro26/mcp-taiga
tags: [mcp, tasks-project-management]
---

# negoro26/mcp-taiga

> [!info] Small context
> Taiga project management: issues, user stories, tasks, epics, sprints, comments, attachments and wiki via a compact set of tools.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [negoro26/mcp-taiga](https://github.com/negoro26/mcp-taiga)
- **Official / reference server:** —
- **Listed under:** Product Management

## What it does
Taiga project management: issues, user stories, tasks, epics, sprints, comments, attachments and wiki via a compact set of tools.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "negoro26 - mcp-taiga": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
