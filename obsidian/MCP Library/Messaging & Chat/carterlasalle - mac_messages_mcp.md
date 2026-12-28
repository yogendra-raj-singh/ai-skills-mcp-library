---
type: mcp
category: Messaging & Chat
name: carterlasalle/mac_messages_mcp
repo: carterlasalle/mac_messages_mcp
official: false
source: https://github.com/carterlasalle/mac_messages_mcp
tags: [mcp, messaging-chat]
---

# carterlasalle/mac_messages_mcp

> [!info] Small context
> Query, analyze, send and receive iMessage conversations, with phone number validation, attachments, contacts and group chats.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [carterlasalle/mac_messages_mcp](https://github.com/carterlasalle/mac_messages_mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Query, analyze, send and receive iMessage conversations, with phone number validation, attachments, contacts and group chats.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "carterlasalle - mac_messages_mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
