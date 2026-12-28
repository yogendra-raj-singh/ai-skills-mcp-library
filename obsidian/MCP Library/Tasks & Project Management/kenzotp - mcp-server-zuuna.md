---
type: mcp
category: Tasks & Project Management
name: kenzotp/mcp-server-zuuna
repo: kenzotp/mcp-server-zuuna
official: true
source: https://github.com/kenzotp/mcp-server-zuuna
tags: [mcp, tasks-project-management]
---

# kenzotp/mcp-server-zuuna

> [!info] Small context
> Zuuna developer project management: read and update boards, cards and comments, with cards moved automatically by git activity when PRs merge.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [kenzotp/mcp-server-zuuna](https://github.com/kenzotp/mcp-server-zuuna)
- **Official / reference server:** ✅ yes
- **Listed under:** Product Management

## What it does
Zuuna developer project management: read and update boards, cards and comments, with cards moved automatically by git activity when PRs merge.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kenzotp - mcp-server-zuuna": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
