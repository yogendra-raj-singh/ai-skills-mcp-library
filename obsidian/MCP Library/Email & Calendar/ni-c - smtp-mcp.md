---
type: mcp
category: Email & Calendar
name: ni-c/smtp-mcp
repo: ni-c/smtp-mcp
official: false
source: https://github.com/ni-c/smtp-mcp
tags: [mcp, email-calendar]
---

# ni-c/smtp-mcp

> [!info] Small context
> Send, reply to and forward mail over SMTP, restricted to a recipient allowlist, with each message approved by a person before sending.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [ni-c/smtp-mcp](https://github.com/ni-c/smtp-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Send, reply to and forward mail over SMTP, restricted to a recipient allowlist, with each message approved by a person before sending.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ni-c - smtp-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
