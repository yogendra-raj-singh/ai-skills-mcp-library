---
type: mcp
category: Email & Calendar
name: desek/outlook-local-mcp
repo: desek/outlook-local-mcp
official: false
source: https://github.com/desek/outlook-local-mcp
tags: [mcp, email-calendar]
---

# desek/outlook-local-mcp

> [!info] Small context
> Local Microsoft Outlook calendar and mail via Microsoft Graph, with multi-account support and OS keychain token storage.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [desek/outlook-local-mcp](https://github.com/desek/outlook-local-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Local Microsoft Outlook calendar and mail via Microsoft Graph, with multi-account support and OS keychain token storage.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "desek - outlook-local-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
