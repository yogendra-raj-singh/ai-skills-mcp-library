---
type: mcp
category: Email & Calendar
name: shahabazdev/inxmail-mcp
repo: shahabazdev/inxmail-mcp
official: false
source: https://github.com/shahabazdev/inxmail-mcp
tags: [mcp, email-calendar]
---

# shahabazdev/inxmail-mcp

> [!info] Small context
> Manage Inxmail Commerce transactional emails: events, sendings, bounces, blocklist and blacklist, reactions and delivery tracking.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [shahabazdev/inxmail-mcp](https://github.com/shahabazdev/inxmail-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Manage Inxmail Commerce transactional emails: events, sendings, bounces, blocklist and blacklist, reactions and delivery tracking.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "shahabazdev - inxmail-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
