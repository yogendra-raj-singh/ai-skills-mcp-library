---
type: mcp
category: Email & Calendar
name: littlebearapps/outlook-assistant
repo: littlebearapps/outlook-assistant
official: false
source: https://github.com/littlebearapps/outlook-assistant
tags: [mcp, email-calendar]
---

# littlebearapps/outlook-assistant

> [!info] Small context
> Search an Outlook inbox, send emails, schedule meetings, manage contacts and configure mailbox settings.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [littlebearapps/outlook-assistant](https://github.com/littlebearapps/outlook-assistant)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Search an Outlook inbox, send emails, schedule meetings, manage contacts and configure mailbox settings.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "littlebearapps - outlook-assistant": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
