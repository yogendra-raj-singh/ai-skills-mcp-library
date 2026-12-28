---
type: mcp
category: Email & Calendar
name: wildsurfer/your-mail-mcp
repo: wildsurfer/your-mail-mcp
official: false
source: https://github.com/wildsurfer/your-mail-mcp
tags: [mcp, email-calendar]
---

# wildsurfer/your-mail-mcp

> [!info] Small context
> Read-only, self-hosted search over multiple IMAP accounts, mirrored by mbsync into a local notmuch index. Cannot send, delete or move mail.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [wildsurfer/your-mail-mcp](https://github.com/wildsurfer/your-mail-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Read-only, self-hosted search over multiple IMAP accounts, mirrored by mbsync into a local notmuch index. Cannot send, delete or move mail.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "wildsurfer - your-mail-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
