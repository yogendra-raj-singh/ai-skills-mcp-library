---
type: mcp
category: Productivity & Office
name: Jobicy/remote-jobs-mcp-server
repo: Jobicy/remote-jobs-mcp-server
official: false
source: https://github.com/Jobicy/remote-jobs-mcp-server
tags: [mcp, productivity-office]
---

# Jobicy/remote-jobs-mcp-server

> [!info] Small context
> Search, filter and retrieve live remote job listings from Jobicy.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [Jobicy/remote-jobs-mcp-server](https://github.com/Jobicy/remote-jobs-mcp-server)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Search, filter and retrieve live remote job listings from Jobicy.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jobicy - remote-jobs-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
