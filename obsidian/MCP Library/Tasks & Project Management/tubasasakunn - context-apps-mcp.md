---
type: mcp
category: Tasks & Project Management
name: tubasasakunn/context-apps-mcp
repo: tubasasakunn/context-apps-mcp
official: false
source: https://github.com/tubasasakunn/context-apps-mcp
tags: [mcp, tasks-project-management]
---

# tubasasakunn/context-apps-mcp

> [!info] Small context
> Productivity suite connecting Todo, Idea, Journal and Timer apps.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [tubasasakunn/context-apps-mcp](https://github.com/tubasasakunn/context-apps-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Productivity suite connecting Todo, Idea, Journal and Timer apps.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tubasasakunn - context-apps-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
