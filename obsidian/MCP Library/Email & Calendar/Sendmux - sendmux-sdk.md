---
type: mcp
category: Email & Calendar
name: Sendmux/sendmux-sdk
repo: Sendmux/sendmux-sdk
official: false
source: https://github.com/Sendmux/sendmux-sdk/tree/main/packages/python/mcp
tags: [mcp, email-calendar]
---

# Sendmux/sendmux-sdk

> [!info] Small context
> Email inboxes for AI agents via Sendmux: receive, search and send mail.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [Sendmux/sendmux-sdk](https://github.com/Sendmux/sendmux-sdk/tree/main/packages/python/mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Email inboxes for AI agents via Sendmux: receive, search and send mail.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sendmux - sendmux-sdk": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
