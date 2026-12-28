---
type: mcp
category: Tasks & Project Management
name: tracegazer/clockify-mcp
repo: tracegazer/clockify-mcp
official: false
source: https://github.com/tracegazer/clockify-mcp
tags: [mcp, tasks-project-management]
---

# tracegazer/clockify-mcp

> [!info] Small context
> Clockify time tracking: time entries, projects, reports, invoices, scheduling, time off and approvals. Read-only by default with opt-in writes.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [tracegazer/clockify-mcp](https://github.com/tracegazer/clockify-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Clockify time tracking: time entries, projects, reports, invoices, scheduling, time off and approvals. Read-only by default with opt-in writes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tracegazer - clockify-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
