---
type: mcp
category: Email & Calendar
name: elie222/inbox-zero
repo: elie222/inbox-zero
official: false
source: https://github.com/elie222/inbox-zero
tags: [mcp, email-calendar]
---

# elie222/inbox-zero

> [!info] Small context
> Inbox Zero features on top of Gmail, such as finding emails that need a reply or follow-up.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [elie222/inbox-zero](https://github.com/elie222/inbox-zero)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Inbox Zero features on top of Gmail, such as finding emails that need a reply or follow-up.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "elie222 - inbox-zero": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
