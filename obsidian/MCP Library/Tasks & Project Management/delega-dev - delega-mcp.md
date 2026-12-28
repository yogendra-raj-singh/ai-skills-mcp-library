---
type: mcp
category: Tasks & Project Management
name: delega-dev/delega-mcp
repo: delega-dev/delega-mcp
official: false
source: https://github.com/delega-dev/delega-mcp
tags: [mcp, tasks-project-management]
---

# delega-dev/delega-mcp

> [!info] Small context
> Self-hostable task management for AI agents: create, delegate and track tasks with agent identity, delegation chains, webhooks and persistent context.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [delega-dev/delega-mcp](https://github.com/delega-dev/delega-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Self-hostable task management for AI agents: create, delegate and track tasks with agent identity, delegation chains, webhooks and persistent context.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "delega-dev - delega-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
