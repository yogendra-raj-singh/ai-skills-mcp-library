---
type: mcp
category: Messaging & Chat
name: A1-x-Tech/mcp-google-chat
repo: A1-x-Tech/mcp-google-chat
official: false
source: https://github.com/A1-x-Tech/mcp-google-chat
tags: [mcp, messaging-chat]
---

# A1-x-Tech/mcp-google-chat

> [!info] Small context
> Google Chat API: list and search spaces, read and send messages, and work with threads and reactions.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [A1-x-Tech/mcp-google-chat](https://github.com/A1-x-Tech/mcp-google-chat)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Google Chat API: list and search spaces, read and send messages, and work with threads and reactions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "a1-x-tech - mcp-google-chat": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
