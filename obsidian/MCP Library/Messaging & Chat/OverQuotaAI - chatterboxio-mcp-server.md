---
type: mcp
category: Messaging & Chat
name: OverQuotaAI/chatterboxio-mcp-server
repo: OverQuotaAI/chatterboxio-mcp-server
official: false
source: https://github.com/OverQuotaAI/chatterboxio-mcp-server
tags: [mcp, messaging-chat]
---

# OverQuotaAI/chatterboxio-mcp-server

> [!info] Small context
> Send ChatterBox bots to Zoom and Google Meet meetings and get transcripts and recordings.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [OverQuotaAI/chatterboxio-mcp-server](https://github.com/OverQuotaAI/chatterboxio-mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Send ChatterBox bots to Zoom and Google Meet meetings and get transcripts and recordings.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "overquotaai - chatterboxio-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
