---
type: mcp
category: Cloud & DevOps
name: HostTracker/mcp
repo: HostTracker/mcp
official: true
source: https://github.com/HostTracker/mcp
tags: [mcp, cloud-devops]
---

# HostTracker/mcp

> [!info] Small context
> Website uptime monitoring: instant HTTP, ping, port, DNS, WHOIS, blacklist and page-speed checks, plus monitors, webhooks, incidents and status pages.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [HostTracker/mcp](https://github.com/HostTracker/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Website uptime monitoring: instant HTTP, ping, port, DNS, WHOIS, blacklist and page-speed checks, plus monitors, webhooks, incidents and status pages.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hosttracker - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
