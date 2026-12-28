---
type: mcp
category: Notes & Knowledge
name: nicolascroce/keepsake-mcp
repo: nicolascroce/keepsake-mcp
official: false
source: https://github.com/nicolascroce/keepsake-mcp
tags: [mcp, notes-knowledge]
---

# nicolascroce/keepsake-mcp

> [!info] Small context
> Personal CRM: manage contacts, interactions, tasks, notes, a daily journal and tags.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [nicolascroce/keepsake-mcp](https://github.com/nicolascroce/keepsake-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Personal CRM: manage contacts, interactions, tasks, notes, a daily journal and tags.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nicolascroce - keepsake-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
