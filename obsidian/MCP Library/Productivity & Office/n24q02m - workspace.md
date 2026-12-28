---
type: mcp
category: Productivity & Office
name: n24q02m/workspace
repo: n24q02m/workspace
official: false
source: https://github.com/n24q02m/workspace
tags: [mcp, productivity-office]
---

# n24q02m/workspace

> [!info] Small context
> Google Workspace MCP server for Drive, Docs, Sheets, Slides, Gmail, and Calendar with per-user OAuth.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [n24q02m/workspace](https://github.com/n24q02m/workspace)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Google Workspace MCP server for Drive, Docs, Sheets, Slides, Gmail, and Calendar with per-user OAuth.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "n24q02m - workspace": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
