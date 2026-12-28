---
type: mcp
category: Messaging & Chat
name: areweai/tsgram-mcp
repo: areweai/tsgram-mcp
official: false
source: https://github.com/areweai/tsgram-mcp
tags: [mcp, messaging-chat]
---

# areweai/tsgram-mcp

> [!info] Small context
> Use Claude with local workspace access from Telegram on your phone: read, write and code on the go.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [areweai/tsgram-mcp](https://github.com/areweai/tsgram-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Use Claude with local workspace access from Telegram on your phone: read, write and code on the go.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "areweai - tsgram-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
