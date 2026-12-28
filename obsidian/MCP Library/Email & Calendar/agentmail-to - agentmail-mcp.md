---
type: mcp
category: Email & Calendar
name: agentmail-to/agentmail-mcp
repo: agentmail-to/agentmail-mcp
official: false
source: https://github.com/agentmail-to/agentmail-mcp
tags: [mcp, email-calendar]
---

# agentmail-to/agentmail-mcp

> [!info] Small context
> Email for AI agents: create inboxes on the fly to send, receive and act on email.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [agentmail-to/agentmail-mcp](https://github.com/agentmail-to/agentmail-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Email for AI agents: create inboxes on the fly to send, receive and act on email.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "agentmail-to - agentmail-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
