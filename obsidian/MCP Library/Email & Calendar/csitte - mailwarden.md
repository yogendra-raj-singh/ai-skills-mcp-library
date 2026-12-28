---
type: mcp
category: Email & Calendar
name: csitte/mailwarden
repo: csitte/mailwarden
official: false
source: https://github.com/csitte/mailwarden
tags: [mcp, email-calendar]
---

# csitte/mailwarden

> [!info] Small context
> Gmail mailbox control via the live Gmail API: search, read, label, archive, trash, download attachments and snooze threads until a date.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [csitte/mailwarden](https://github.com/csitte/mailwarden)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Gmail mailbox control via the live Gmail API: search, read, label, archive, trash, download attachments and snooze threads until a date.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "csitte - mailwarden": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
