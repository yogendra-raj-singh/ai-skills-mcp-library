---
type: mcp
category: Notes & Knowledge
name: KuvopLLC/better-bear
repo: KuvopLLC/better-bear
official: false
source: https://github.com/KuvopLLC/better-bear/tree/main/mcp-server
tags: [mcp, notes-knowledge]
---

# KuvopLLC/better-bear

> [!info] Small context
> Bear notes via CloudKit: CRUD, tags, TODOs, attachments, search, front matter, stats and health checks.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [KuvopLLC/better-bear](https://github.com/KuvopLLC/better-bear/tree/main/mcp-server)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Bear notes via CloudKit: CRUD, tags, TODOs, attachments, search, front matter, stats and health checks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kuvopllc - better-bear": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
