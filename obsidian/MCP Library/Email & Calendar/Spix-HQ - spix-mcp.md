---
type: mcp
category: Email & Calendar
name: Spix-HQ/spix-mcp
repo: Spix-HQ/spix-mcp
official: false
source: https://github.com/Spix-HQ/spix-mcp
tags: [mcp, email-calendar]
---

# Spix-HQ/spix-mcp

> [!info] Small context
> Phone numbers and voice for AI agents: make and receive calls, send email and manage contacts.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [Spix-HQ/spix-mcp](https://github.com/Spix-HQ/spix-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Phone numbers and voice for AI agents: make and receive calls, send email and manage contacts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "spix-hq - spix-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
