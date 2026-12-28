---
type: mcp
category: Tasks & Project Management
name: fenbs-ai/fenbs-mcp
repo: fenbs-ai/fenbs-mcp
official: true
source: https://github.com/fenbs-ai/fenbs-mcp
tags: [mcp, tasks-project-management]
---

# fenbs-ai/fenbs-mcp

> [!info] Small context
> fenbs project board where people and AI assistants are members with roles: tasks, decisions with sign-off, testing notes and project rules, every change signed. Remote server at https://fenbs.ai/api/mcp or `npx -y fenbs-mcp`.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [fenbs-ai/fenbs-mcp](https://github.com/fenbs-ai/fenbs-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Product Management

## What it does
fenbs project board where people and AI assistants are members with roles: tasks, decisions with sign-off, testing notes and project rules, every change signed. Remote server at https://fenbs.ai/api/mcp or `npx -y fenbs-mcp`.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "fenbs-ai - fenbs-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
