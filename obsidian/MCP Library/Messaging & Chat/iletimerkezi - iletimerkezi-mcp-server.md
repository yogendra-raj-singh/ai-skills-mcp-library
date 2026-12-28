---
type: mcp
category: Messaging & Chat
name: iletimerkezi/iletimerkezi-mcp-server
repo: iletimerkezi/iletimerkezi-mcp-server
official: true
source: https://github.com/iletimerkezi/iletimerkezi-mcp-server
tags: [mcp, messaging-chat]
---

# iletimerkezi/iletimerkezi-mcp-server

> [!info] Small context
> Send SMS, query delivery reports, manage senders and blacklists, and register and check İYS (Turkish consent registry) records via the iletiMerkezi API.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [iletimerkezi/iletimerkezi-mcp-server](https://github.com/iletimerkezi/iletimerkezi-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Send SMS, query delivery reports, manage senders and blacklists, and register and check İYS (Turkish consent registry) records via the iletiMerkezi API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "iletimerkezi - iletimerkezi-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
