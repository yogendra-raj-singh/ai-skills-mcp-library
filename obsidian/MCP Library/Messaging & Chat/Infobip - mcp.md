---
type: mcp
category: Messaging & Chat
name: Infobip/mcp
repo: infobip/mcp
official: true
source: https://github.com/infobip/mcp
tags: [mcp, messaging-chat]
---

# Infobip/mcp

> [!info] Small context
> Infobip cloud communications: send and receive SMS and RCS, use WhatsApp and Viber, automate communication workflows and manage customer data.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [Infobip/mcp](https://github.com/infobip/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Infobip cloud communications: send and receive SMS and RCS, use WhatsApp and Viber, automate communication workflows and manage customer data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "infobip - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
