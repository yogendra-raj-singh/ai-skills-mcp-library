---
type: mcp
category: Email & Calendar
name: churichard/fluxmail
repo: churichard/fluxmail
official: true
source: https://github.com/churichard/fluxmail
tags: [mcp, email-calendar]
---

# churichard/fluxmail

> [!info] Small context
> Self-hosted email for Gmail, Microsoft 365, Outlook.com and IMAP/SMTP: read, search, draft, send, schedule and organize mail, with per-client permissions.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [churichard/fluxmail](https://github.com/churichard/fluxmail)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Self-hosted email for Gmail, Microsoft 365, Outlook.com and IMAP/SMTP: read, search, draft, send, schedule and organize mail, with per-client permissions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "churichard - fluxmail": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
