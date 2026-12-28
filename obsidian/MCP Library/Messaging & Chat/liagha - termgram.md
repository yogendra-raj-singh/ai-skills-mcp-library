---
type: mcp
category: Messaging & Chat
name: liagha/termgram
repo: liagha/termgram
official: false
source: https://github.com/liagha/termgram
tags: [mcp, messaging-chat]
---

# liagha/termgram

> [!info] Small context
> Terminal Telegram client over MTProto: CLI for messages, media and contacts, plus an MCP server that sends notifications when new messages arrive.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [liagha/termgram](https://github.com/liagha/termgram)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Terminal Telegram client over MTProto: CLI for messages, media and contacts, plus an MCP server that sends notifications when new messages arrive.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "liagha - termgram": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
