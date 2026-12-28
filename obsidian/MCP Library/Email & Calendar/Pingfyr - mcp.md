---
type: mcp
category: Email & Calendar
name: Pingfyr/mcp
repo: Pingfyr/mcp
official: true
source: https://github.com/Pingfyr/mcp
tags: [mcp, email-calendar]
---

# Pingfyr/mcp

> [!info] Small context
> Schedule reminders, notifications and webhooks with the Pingfyr scheduled delivery API.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [Pingfyr/mcp](https://github.com/Pingfyr/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Schedule reminders, notifications and webhooks with the Pingfyr scheduled delivery API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pingfyr - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
