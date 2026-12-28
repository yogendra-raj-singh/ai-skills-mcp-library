---
type: mcp
category: Tasks & Project Management
name: squidcode/timebook-cli
repo: squidcode/timebook-cli
official: true
source: https://github.com/squidcode/timebook-cli
tags: [mcp, tasks-project-management]
---

# squidcode/timebook-cli

> [!info] Small context
> Time tracking, invoicing and bookkeeping with Timebook: manage clients and projects, start and stop timers, and log, update and delete time entries.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [squidcode/timebook-cli](https://github.com/squidcode/timebook-cli)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Time tracking, invoicing and bookkeeping with Timebook: manage clients and projects, start and stop timers, and log, update and delete time entries.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "squidcode - timebook-cli": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
