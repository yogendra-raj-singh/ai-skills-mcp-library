---
type: mcp
category: Productivity & Office
name: OperatorNest/mcp-tools
repo: OperatorNest/mcp-tools
official: false
source: https://github.com/OperatorNest/mcp-tools
tags: [mcp, productivity-office]
---

# OperatorNest/mcp-tools

> [!info] Small context
> Calculate API and subscription costs, shared meeting times, recurring schedules and cron matches.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [OperatorNest/mcp-tools](https://github.com/OperatorNest/mcp-tools)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Calculate API and subscription costs, shared meeting times, recurring schedules and cron matches.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "operatornest - mcp-tools": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
