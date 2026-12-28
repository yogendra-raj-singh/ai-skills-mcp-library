---
type: mcp
category: Tasks & Project Management
name: teamwork/mcp
repo: teamwork/mcp
official: true
source: https://github.com/teamwork/mcp
tags: [mcp, tasks-project-management]
---

# teamwork/mcp

> [!info] Small context
> Project and resource management for client projects with Teamwork.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [teamwork/mcp](https://github.com/teamwork/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Project and resource management for client projects with Teamwork.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "teamwork - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
