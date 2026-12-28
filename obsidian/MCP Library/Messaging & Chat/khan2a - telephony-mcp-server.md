---
type: mcp
category: Messaging & Chat
name: khan2a/telephony-mcp-server
repo: khan2a/telephony-mcp-server
official: false
source: https://github.com/khan2a/telephony-mcp-server
tags: [mcp, messaging-chat]
---

# khan2a/telephony-mcp-server

> [!info] Small context
> Telephony via Vonage APIs: automate voice calls with speech-to-text call summaries, send and receive SMS, and detect voicemail.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [khan2a/telephony-mcp-server](https://github.com/khan2a/telephony-mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Telephony via Vonage APIs: automate voice calls with speech-to-text call summaries, send and receive SMS, and detect voicemail.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "khan2a - telephony-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
