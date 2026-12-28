---
type: mcp
category: Messaging & Chat
name: sendchamp/ai
repo: sendchamp/ai
official: true
source: https://github.com/sendchamp/ai
tags: [mcp, messaging-chat]
---

# sendchamp/ai

> [!info] Small context
> Read-only search over Sendchamp documentation for SMS, OTP verification and Africa-specific routing.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [sendchamp/ai](https://github.com/sendchamp/ai)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Read-only search over Sendchamp documentation for SMS, OTP verification and Africa-specific routing.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sendchamp - ai": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
