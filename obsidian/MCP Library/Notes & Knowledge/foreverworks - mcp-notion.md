---
type: mcp
category: Notes & Knowledge
name: foreverworks/mcp-notion
repo: foreverworks/mcps
official: false
source: https://github.com/foreverworks/mcps/tree/main/servers/notion
tags: [mcp, notes-knowledge]
---

# foreverworks/mcp-notion

> [!info] Small context
> Search, read and write your Notion workspaces, with pages as Markdown and typed database queries.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [foreverworks/mcp-notion](https://github.com/foreverworks/mcps/tree/main/servers/notion)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Search, read and write your Notion workspaces, with pages as Markdown and typed database queries.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "foreverworks - mcp-notion": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
