---
type: mcp
category: Email & Calendar
name: TheSameAbramovych/qmailing-mcp-server
repo: TheSameAbramovych/qmailing-mcp-server
official: false
source: https://github.com/TheSameAbramovych/qmailing-mcp-server
tags: [mcp, email-calendar]
---

# TheSameAbramovych/qmailing-mcp-server

> [!info] Small context
> Read and send email, and manage mailboxes, custom domains and webhooks via the QMailing API.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [TheSameAbramovych/qmailing-mcp-server](https://github.com/TheSameAbramovych/qmailing-mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Read and send email, and manage mailboxes, custom domains and webhooks via the QMailing API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thesameabramovych - qmailing-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
