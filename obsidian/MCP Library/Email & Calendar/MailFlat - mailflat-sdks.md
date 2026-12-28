---
type: mcp
category: Email & Calendar
name: MailFlat/mailflat-sdks
repo: MailFlat/mailflat-sdks
official: false
source: https://github.com/MailFlat/mailflat-sdks/tree/main/packages/mcp
tags: [mcp, email-calendar]
---

# MailFlat/mailflat-sdks

> [!info] Small context
> Email inboxes for agents that return one-time codes as a field. Addresses are permanent; messages expire after a configurable retention window.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [MailFlat/mailflat-sdks](https://github.com/MailFlat/mailflat-sdks/tree/main/packages/mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Email inboxes for agents that return one-time codes as a field. Addresses are permanent; messages expire after a configurable retention window.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mailflat - mailflat-sdks": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
