---
type: mcp
category: Notes & Knowledge
name: Fisher521/burn-mcp-server
repo: Fisher521/burn-mcp-server
official: false
source: https://github.com/Fisher521/burn-mcp-server
tags: [mcp, notes-knowledge]
---

# Fisher521/burn-mcp-server

> [!info] Small context
> Search, triage and organize bookmarks saved in the Burn 451 read-later app as a knowledge base.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [Fisher521/burn-mcp-server](https://github.com/Fisher521/burn-mcp-server)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Search, triage and organize bookmarks saved in the Burn 451 read-later app as a knowledge base.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "fisher521 - burn-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
