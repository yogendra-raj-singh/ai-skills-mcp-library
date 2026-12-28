---
type: mcp
category: Messaging & Chat
name: joinly-ai/joinly
repo: joinly-ai/joinly
official: false
source: https://github.com/joinly-ai/joinly
tags: [mcp, messaging-chat]
---

# joinly-ai/joinly

> [!info] Small context
> Send bots to browser-based meetings (Zoom, Teams, Google Meet) to gather live transcripts, speak text and post in the meeting chat.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [joinly-ai/joinly](https://github.com/joinly-ai/joinly)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Send bots to browser-based meetings (Zoom, Teams, Google Meet) to gather live transcripts, speak text and post in the meeting chat.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "joinly-ai - joinly": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
