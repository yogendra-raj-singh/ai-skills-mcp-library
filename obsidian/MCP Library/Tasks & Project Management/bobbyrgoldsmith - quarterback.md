---
type: mcp
category: Tasks & Project Management
name: bobbyrgoldsmith/quarterback
repo: bobbyrgoldsmith/quarterback
official: false
source: https://github.com/bobbyrgoldsmith/quarterback
tags: [mcp, tasks-project-management]
---

# bobbyrgoldsmith/quarterback

> [!info] Small context
> Task prioritization and agent orchestration across projects: multi-factor scoring, document analysis, agent dispatch and time-aware planning.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [bobbyrgoldsmith/quarterback](https://github.com/bobbyrgoldsmith/quarterback)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Task prioritization and agent orchestration across projects: multi-factor scoring, document analysis, agent dispatch and time-aware planning.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bobbyrgoldsmith - quarterback": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
