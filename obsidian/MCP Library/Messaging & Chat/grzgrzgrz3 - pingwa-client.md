---
type: mcp
category: Messaging & Chat
name: grzgrzgrz3/pingwa-client
repo: grzgrzgrz3/pingwa-client
official: false
source: https://github.com/grzgrzgrz3/pingwa-client
tags: [mcp, messaging-chat]
---

# grzgrzgrz3/pingwa-client

> [!info] Small context
> Two-way WhatsApp notifications for AI agents: send messages, ask questions with tap-to-answer buttons and check replies, without a Meta account.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [grzgrzgrz3/pingwa-client](https://github.com/grzgrzgrz3/pingwa-client)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Two-way WhatsApp notifications for AI agents: send messages, ask questions with tap-to-answer buttons and check replies, without a Meta account.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "grzgrzgrz3 - pingwa-client": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
