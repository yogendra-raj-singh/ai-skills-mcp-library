---
type: mcp
category: Tasks & Project Management
name: mayeu20/nerdychefs-mcp
repo: mayeu20/nerdychefs-mcp
official: false
source: https://github.com/mayeu20/nerdychefs-mcp
tags: [mcp, tasks-project-management]
---

# mayeu20/nerdychefs-mcp

> [!info] Small context
> Search and browse the NerdyChefs.ai prompt library by task, open prompt packs or pick a random prompt.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [mayeu20/nerdychefs-mcp](https://github.com/mayeu20/nerdychefs-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Search and browse the NerdyChefs.ai prompt library by task, open prompt packs or pick a random prompt.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mayeu20 - nerdychefs-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
