---
type: mcp
category: Email & Calendar
name: imdinu/apple-mail-mcp
repo: imdinu/apple-mail-mcp
official: false
source: https://github.com/imdinu/apple-mail-mcp
tags: [mcp, email-calendar]
---

# imdinu/apple-mail-mcp

> [!info] Small context
> Apple Mail access: list accounts and mailboxes, fetch emails with filters, full-text search via an FTS5 index and extract attachments.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [imdinu/apple-mail-mcp](https://github.com/imdinu/apple-mail-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Apple Mail access: list accounts and mailboxes, fetch emails with filters, full-text search via an FTS5 index and extract attachments.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "imdinu - apple-mail-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
