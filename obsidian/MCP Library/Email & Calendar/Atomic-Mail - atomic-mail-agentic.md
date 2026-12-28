---
type: mcp
category: Email & Calendar
name: Atomic-Mail/atomic-mail-agentic
repo: Atomic-Mail/atomic-mail-agentic
official: false
source: https://github.com/Atomic-Mail/atomic-mail-agentic
tags: [mcp, email-calendar]
---

# Atomic-Mail/atomic-mail-agentic

> [!info] Small context
> Email for AI agents: autonomous inbox registration via proof-of-work, custom domains, and sending and receiving over the open JMAP standard.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [Atomic-Mail/atomic-mail-agentic](https://github.com/Atomic-Mail/atomic-mail-agentic)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Email for AI agents: autonomous inbox registration via proof-of-work, custom domains, and sending and receiving over the open JMAP standard.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "atomic-mail - atomic-mail-agentic": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
