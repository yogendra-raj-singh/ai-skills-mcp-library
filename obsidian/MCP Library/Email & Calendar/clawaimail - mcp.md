---
type: mcp
category: Email & Calendar
name: clawaimail/mcp
repo: joansongjr/clawaimail
official: false
source: https://github.com/joansongjr/clawaimail
tags: [mcp, email-calendar]
---

# clawaimail/mcp

> [!info] Small context
> Email infrastructure for AI agents: create inboxes on the fly, send and receive email, search messages and manage threads.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [clawaimail/mcp](https://github.com/joansongjr/clawaimail)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Email infrastructure for AI agents: create inboxes on the fly, send and receive email, search messages and manage threads.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "clawaimail - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
