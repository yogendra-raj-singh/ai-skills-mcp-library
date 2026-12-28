---
type: mcp
category: Weather & Environment
name: aparajithn/agent-deploy-dashboard-mcp
repo: aparajithn/agent-deploy-dashboard-mcp
official: false
source: https://github.com/aparajithn/agent-deploy-dashboard-mcp
tags: [mcp, weather-environment]
---

# aparajithn/agent-deploy-dashboard-mcp

> [!info] Small context
> Unified deployment dashboard for Vercel, Render, Railway and Fly.io: deploy status, logs, environment variables, rollbacks and health checks.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [aparajithn/agent-deploy-dashboard-mcp](https://github.com/aparajithn/agent-deploy-dashboard-mcp)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Unified deployment dashboard for Vercel, Render, Railway and Fly.io: deploy status, logs, environment variables, rollbacks and health checks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "aparajithn - agent-deploy-dashboard-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
