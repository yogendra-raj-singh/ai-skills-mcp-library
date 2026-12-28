---
type: mcp
category: Tasks & Project Management
name: 2nd1st/open-mcp-apps
repo: 2nd1st/open-mcp-apps
official: false
source: https://github.com/2nd1st/open-mcp-apps
tags: [mcp, tasks-project-management]
---

# 2nd1st/open-mcp-apps

> [!info] Small context
> MCP Apps engine for building and reusing interactive UI apps such as todo boards, habit trackers and dashboards, backed by persistent data.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [2nd1st/open-mcp-apps](https://github.com/2nd1st/open-mcp-apps)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
MCP Apps engine for building and reusing interactive UI apps such as todo boards, habit trackers and dashboards, backed by persistent data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "2nd1st - open-mcp-apps": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
