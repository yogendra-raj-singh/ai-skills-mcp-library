---
type: mcp
category: Tasks & Project Management
name: bit2beat/bitrix24-mcp
repo: bit2beat/bitrix24-mcp
official: false
source: https://github.com/bit2beat/bitrix24-mcp
tags: [mcp, tasks-project-management]
---

# bit2beat/bitrix24-mcp

> [!info] Small context
> Connect to Bitrix24: CRM, tasks, disk, calendar, chat, business processes, telephony and product catalog.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [bit2beat/bitrix24-mcp](https://github.com/bit2beat/bitrix24-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Connect to Bitrix24: CRM, tasks, disk, calendar, chat, business processes, telephony and product catalog.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bit2beat - bitrix24-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
