---
type: mcp
category: Tasks & Project Management
name: alex13slem/openproject-codex-plugin
repo: alex13slem/openproject-codex-plugin
official: false
source: https://github.com/alex13slem/openproject-codex-plugin
tags: [mcp, tasks-project-management]
---

# alex13slem/openproject-codex-plugin

> [!info] Small context
> OpenProject API v3 with Community Edition support: search, create, update, assign, prioritize and comment on work packages.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [alex13slem/openproject-codex-plugin](https://github.com/alex13slem/openproject-codex-plugin)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
OpenProject API v3 with Community Edition support: search, create, update, assign, prioritize and comment on work packages.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alex13slem - openproject-codex-plugin": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
