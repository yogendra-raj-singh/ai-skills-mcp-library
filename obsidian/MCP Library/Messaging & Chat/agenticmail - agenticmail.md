---
type: mcp
category: Messaging & Chat
name: agenticmail/agenticmail
repo: agenticmail/agenticmail
official: false
source: https://github.com/agenticmail/agenticmail
tags: [mcp, messaging-chat]
---

# agenticmail/agenticmail

> [!info] Small context
> Email and SMS for AI agents via a local mail server: disposable inboxes, sending and receiving email, and fetching verification codes.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [agenticmail/agenticmail](https://github.com/agenticmail/agenticmail)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Email and SMS for AI agents via a local mail server: disposable inboxes, sending and receiving email, and fetching verification codes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "agenticmail - agenticmail": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
