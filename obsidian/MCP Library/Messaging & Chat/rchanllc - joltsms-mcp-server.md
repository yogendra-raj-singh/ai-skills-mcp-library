---
type: mcp
category: Messaging & Chat
name: rchanllc/joltsms-mcp-server
repo: rchanllc/joltsms-mcp-server
official: false
source: https://github.com/rchanllc/joltsms-mcp-server
tags: [mcp, messaging-chat]
---

# rchanllc/joltsms-mcp-server

> [!info] Small context
> Provision dedicated real-SIM US phone numbers, receive and poll inbound SMS, and extract OTP codes for phone verification.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [rchanllc/joltsms-mcp-server](https://github.com/rchanllc/joltsms-mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Provision dedicated real-SIM US phone numbers, receive and poll inbound SMS, and extract OTP codes for phone verification.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rchanllc - joltsms-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
