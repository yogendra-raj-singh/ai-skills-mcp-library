---
type: mcp
category: Cloud & DevOps
name: Mopra/exit1.dev.mcp
repo: Mopra/exit1.dev.mcp
official: true
source: https://github.com/Mopra/exit1.dev.mcp
tags: [mcp, cloud-devops]
---

# Mopra/exit1.dev.mcp

> [!info] Small context
> Official MCP server for exit1.dev uptime monitoring: create, update, pause and delete website, API, redirect, ping, TCP, DNS, domain expiry and heartbeat monitors, read uptime stats and check history, read status pages, and set up email and webhook alerts. `npx -y exit1-mcp`

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [Mopra/exit1.dev.mcp](https://github.com/Mopra/exit1.dev.mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Official MCP server for exit1.dev uptime monitoring: create, update, pause and delete website, API, redirect, ping, TCP, DNS, domain expiry and heartbeat monitors, read uptime stats and check history, read status pages, and set up email and webhook alerts. `npx -y exit1-mcp`

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mopra - exit1.dev.mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
