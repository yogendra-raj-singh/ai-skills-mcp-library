---
type: mcp
category: Email & Calendar
name: parasxos/apple-mail-mcp
repo: parasxos/apple-mail-mcp
official: false
source: https://github.com/parasxos/apple-mail-mcp
tags: [mcp, email-calendar]
---

# parasxos/apple-mail-mcp

> [!info] Small context
> Apple Mail with indexed full-text search, verified multi-identity sending, scheduled sends, plan-then-apply triage and a local audit ledger.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [parasxos/apple-mail-mcp](https://github.com/parasxos/apple-mail-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Apple Mail with indexed full-text search, verified multi-identity sending, scheduled sends, plan-then-apply triage and a local audit ledger.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "parasxos - apple-mail-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
