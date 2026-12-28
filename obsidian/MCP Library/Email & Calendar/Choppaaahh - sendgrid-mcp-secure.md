---
type: mcp
category: Email & Calendar
name: Choppaaahh/sendgrid-mcp-secure
repo: Choppaaahh/sendgrid-mcp-secure
official: false
source: https://github.com/Choppaaahh/sendgrid-mcp-secure
tags: [mcp, email-calendar]
---

# Choppaaahh/sendgrid-mcp-secure

> [!info] Small context
> Security-focused SendGrid email sending with recipient/domain allowlists, send caps, review mode, an audit log and no silent BCC.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [Choppaaahh/sendgrid-mcp-secure](https://github.com/Choppaaahh/sendgrid-mcp-secure)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Security-focused SendGrid email sending with recipient/domain allowlists, send caps, review mode, an audit log and no silent BCC.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "choppaaahh - sendgrid-mcp-secure": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
