---
type: mcp
category: Messaging & Chat
name: socialgroundco/hellohop-mcp
repo: socialgroundco/hellohop-mcp
official: false
source: https://github.com/socialgroundco/hellohop-mcp
tags: [mcp, messaging-chat]
---

# socialgroundco/hellohop-mcp

> [!info] Small context
> HelloHop WhatsApp API: read chats and groups, send messages when allowed, and run groups and communities from an AI agent. Free sandbox.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [socialgroundco/hellohop-mcp](https://github.com/socialgroundco/hellohop-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
HelloHop WhatsApp API: read chats and groups, send messages when allowed, and run groups and communities from an AI agent. Free sandbox.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "socialgroundco - hellohop-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
