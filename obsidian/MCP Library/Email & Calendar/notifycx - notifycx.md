---
type: mcp
category: Email & Calendar
name: notifycx/notifycx
repo: notifycx/notifycx
official: true
source: https://github.com/notifycx/notifycx/tree/main/mcp
tags: [mcp, email-calendar]
---

# notifycx/notifycx

> [!info] Small context
> Official Notify MCP: send transactional email, rehearse sends, verify sending domains (SPF/DKIM), and manage webhooks and logs. `npx -y notifycx-mcp`

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [notifycx/notifycx](https://github.com/notifycx/notifycx/tree/main/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Official Notify MCP: send transactional email, rehearse sends, verify sending domains (SPF/DKIM), and manage webhooks and logs. `npx -y notifycx-mcp`

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "notifycx - notifycx": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
