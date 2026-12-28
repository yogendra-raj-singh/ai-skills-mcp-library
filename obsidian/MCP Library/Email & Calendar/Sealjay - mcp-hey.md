---
type: mcp
category: Email & Calendar
name: Sealjay/mcp-hey
repo: Sealjay/mcp-hey
official: false
source: https://github.com/Sealjay/mcp-hey
tags: [mcp, email-calendar]
---

# Sealjay/mcp-hey

> [!info] Small context
> Local access to Hey.com email via a cached session: read, search, send, reply and manage the Screener.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [Sealjay/mcp-hey](https://github.com/Sealjay/mcp-hey)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Local access to Hey.com email via a cached session: read, search, send, reply and manage the Screener.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sealjay - mcp-hey": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
