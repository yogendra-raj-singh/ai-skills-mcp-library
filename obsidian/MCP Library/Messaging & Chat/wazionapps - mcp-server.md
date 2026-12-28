---
type: mcp
category: Messaging & Chat
name: wazionapps/mcp-server
repo: wazionapps/mcp-server
official: false
source: https://github.com/wazionapps/mcp-server
tags: [mcp, messaging-chat]
---

# wazionapps/mcp-server

> [!info] Small context
> WhatsApp Business tools: send messages, automate workflows, run campaigns and manage CRM.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [wazionapps/mcp-server](https://github.com/wazionapps/mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
WhatsApp Business tools: send messages, automate workflows, run campaigns and manage CRM.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "wazionapps - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
