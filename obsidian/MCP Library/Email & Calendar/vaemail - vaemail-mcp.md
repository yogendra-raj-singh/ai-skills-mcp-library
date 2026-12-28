---
type: mcp
category: Email & Calendar
name: vaemail/vaemail-mcp
repo: vaemail/vaemail-mcp
official: false
source: https://github.com/vaemail/vaemail-mcp
tags: [mcp, email-calendar]
---

# vaemail/vaemail-mcp

> [!info] Small context
> Send transactional email, authenticate sending domains, track delivery and diagnose deliverability, with scoped API keys and dry-run mode.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [vaemail/vaemail-mcp](https://github.com/vaemail/vaemail-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Send transactional email, authenticate sending domains, track delivery and diagnose deliverability, with scoped API keys and dry-run mode.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vaemail - vaemail-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
