---
type: mcp
category: Productivity & Office
name: conorbronsdon/gws-mcp-server
repo: conorbronsdon/gws-mcp-server
official: false
source: https://github.com/conorbronsdon/gws-mcp-server
tags: [mcp, productivity-office]
---

# conorbronsdon/gws-mcp-server

> [!info] Small context
> Google Workspace tools for Drive, Sheets, Calendar, Docs and Gmail via the gws CLI.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [conorbronsdon/gws-mcp-server](https://github.com/conorbronsdon/gws-mcp-server)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Google Workspace tools for Drive, Sheets, Calendar, Docs and Gmail via the gws CLI.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "conorbronsdon - gws-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
