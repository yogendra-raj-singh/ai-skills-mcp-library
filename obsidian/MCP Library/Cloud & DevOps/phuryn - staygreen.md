---
type: mcp
category: Cloud & DevOps
name: phuryn/staygreen
repo: phuryn/staygreen
official: true
source: https://github.com/phuryn/staygreen
tags: [mcp, cloud-devops]
---

# phuryn/staygreen

> [!info] Small context
> Uptime and incident monitoring for apps built with coding agents: read status, uptime, response times, incident evidence and SSL/domain expiry; scan an app; set up its website check, cron heartbeats and status page in one call; draft incident updates. `npx -y staygreen mcp`, also hosted at `https://staygreen.io/mcp` (OAuth).

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [phuryn/staygreen](https://github.com/phuryn/staygreen)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Uptime and incident monitoring for apps built with coding agents: read status, uptime, response times, incident evidence and SSL/domain expiry; scan an app; set up its website check, cron heartbeats and status page in one call; draft incident updates. `npx -y staygreen mcp`, also hosted at `https://staygreen.io/mcp` (OAuth).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "phuryn - staygreen": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
