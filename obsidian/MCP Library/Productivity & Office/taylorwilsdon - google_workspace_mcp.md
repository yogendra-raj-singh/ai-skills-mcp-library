---
type: mcp
category: Productivity & Office
name: taylorwilsdon/google_workspace_mcp
repo: taylorwilsdon/google_workspace_mcp
official: false
source: https://github.com/taylorwilsdon/google_workspace_mcp
tags: [mcp, productivity-office]
---

# taylorwilsdon/google_workspace_mcp

> [!info] Small context
> Google Workspace integration covering Calendar, Drive, Gmail, Docs, Forms, Chat, Slides and Sheets.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [taylorwilsdon/google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Google Workspace integration covering Calendar, Drive, Gmail, Docs, Forms, Chat, Slides and Sheets.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "taylorwilsdon - google_workspace_mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
