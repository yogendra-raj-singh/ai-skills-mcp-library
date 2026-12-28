---
type: mcp
category: Cloud & DevOps
name: bartekrutkowski/watchgoose-mcp
repo: bartekrutkowski/watchgoose-mcp
official: true
source: https://github.com/bartekrutkowski/watchgoose-mcp
tags: [mcp, cloud-devops]
---

# bartekrutkowski/watchgoose-mcp

> [!info] Small context
> Monitor cron jobs, backups, Kubernetes jobs and other scheduled tasks in Watchgoose. Read-only by default; check changes require explicit consent.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [bartekrutkowski/watchgoose-mcp](https://github.com/bartekrutkowski/watchgoose-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Monitor cron jobs, backups, Kubernetes jobs and other scheduled tasks in Watchgoose. Read-only by default; check changes require explicit consent.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bartekrutkowski - watchgoose-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
