---
type: mcp
category: Cloud & DevOps
name: tp322d/lastping-app
repo: tp322d/lastping-app
official: true
source: https://github.com/tp322d/lastping-app
tags: [mcp, cloud-devops]
---

# tp322d/lastping-app

> [!info] Small context
> Dead man's switch monitoring for AI agents, cron jobs and CI/CD pipelines: alerts when runs go silent, stall, fail or loop, with incident details.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [tp322d/lastping-app](https://github.com/tp322d/lastping-app)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Dead man's switch monitoring for AI agents, cron jobs and CI/CD pipelines: alerts when runs go silent, stall, fail or loop, with incident details.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tp322d - lastping-app": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
