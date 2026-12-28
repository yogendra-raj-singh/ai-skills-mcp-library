---
type: mcp
category: Cloud & DevOps
name: uptybots/mcp-server
repo: uptybots/mcp-server
official: true
source: https://github.com/uptybots/mcp-server
tags: [mcp, cloud-devops]
---

# uptybots/mcp-server

> [!info] Small context
> Uptime monitoring for websites, APIs, SSL certificates, domain expiry, ping and TCP/UDP ports: manage monitors and view incidents and uptime history.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [uptybots/mcp-server](https://github.com/uptybots/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Uptime monitoring for websites, APIs, SSL certificates, domain expiry, ping and TCP/UDP ports: manage monitors and view incidents and uptime history.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "uptybots - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
