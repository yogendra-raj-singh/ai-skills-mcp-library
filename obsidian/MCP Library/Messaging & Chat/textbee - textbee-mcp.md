---
type: mcp
category: Messaging & Chat
name: textbee/textbee-mcp
repo: textbee/textbee-mcp
official: false
source: https://github.com/textbee/textbee-mcp
tags: [mcp, messaging-chat]
---

# textbee/textbee-mcp

> [!info] Small context
> Send and read SMS through your own Android phone via textbee, the open-source SMS gateway, including replies, codes and delivery status.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [textbee/textbee-mcp](https://github.com/textbee/textbee-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Send and read SMS through your own Android phone via textbee, the open-source SMS gateway, including replies, codes and delivery status.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "textbee - textbee-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
