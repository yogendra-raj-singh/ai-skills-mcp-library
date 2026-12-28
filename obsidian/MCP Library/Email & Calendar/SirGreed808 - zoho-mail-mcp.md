---
type: mcp
category: Email & Calendar
name: SirGreed808/zoho-mail-mcp
repo: SirGreed808/zoho-mail-mcp
official: false
source: https://github.com/SirGreed808/zoho-mail-mcp
tags: [mcp, email-calendar]
---

# SirGreed808/zoho-mail-mcp

> [!info] Small context
> Read, search and send email with Zoho Mail.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [SirGreed808/zoho-mail-mcp](https://github.com/SirGreed808/zoho-mail-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Read, search and send email with Zoho Mail.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sirgreed808 - zoho-mail-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
