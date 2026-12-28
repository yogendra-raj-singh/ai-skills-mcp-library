---
type: mcp
category: Messaging & Chat
name: cometchat/docs-mcp
repo: cometchat/docs-mcp
official: true
source: https://github.com/cometchat/docs-mcp
tags: [mcp, messaging-chat]
---

# cometchat/docs-mcp

> [!info] Small context
> Search CometChat documentation and get curated implementation bundles for adding real-time chat, voice, video and moderation to apps.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [cometchat/docs-mcp](https://github.com/cometchat/docs-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Search CometChat documentation and get curated implementation bundles for adding real-time chat, voice, video and moderation to apps.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cometchat - docs-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
