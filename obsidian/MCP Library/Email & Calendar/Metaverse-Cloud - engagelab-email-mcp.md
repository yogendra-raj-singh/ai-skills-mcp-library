---
type: mcp
category: Email & Calendar
name: Metaverse-Cloud/engagelab-email-mcp
repo: Metaverse-Cloud/engagelab-email-mcp
official: false
source: https://github.com/Metaverse-Cloud/engagelab-email-mcp
tags: [mcp, email-calendar]
---

# Metaverse-Cloud/engagelab-email-mcp

> [!info] Small context
> Send, receive, monitor and reply to email with thread context via EngageLab Email.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [Metaverse-Cloud/engagelab-email-mcp](https://github.com/Metaverse-Cloud/engagelab-email-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Send, receive, monitor and reply to email with thread context via EngageLab Email.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "metaverse-cloud - engagelab-email-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
