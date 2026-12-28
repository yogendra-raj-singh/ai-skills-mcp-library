---
type: mcp
category: Local System & Desktop
name: gerard-kanters/mcp-linux-tools
repo: gerard-kanters/mcp-linux-tools
official: false
source: https://github.com/gerard-kanters/mcp-linux-tools
tags: [mcp, local-system-desktop]
---

# gerard-kanters/mcp-linux-tools

> [!info] Small context
> Administer a Linux server: read files and logs, manage systemd services and cron jobs, run read-only MySQL queries, WP-CLI, Git and sandboxed Python.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [gerard-kanters/mcp-linux-tools](https://github.com/gerard-kanters/mcp-linux-tools)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Administer a Linux server: read files and logs, manage systemd services and cron jobs, run read-only MySQL queries, WP-CLI, Git and sandboxed Python.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gerard-kanters - mcp-linux-tools": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
