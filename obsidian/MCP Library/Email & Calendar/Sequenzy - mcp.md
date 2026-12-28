---
type: mcp
category: Email & Calendar
name: Sequenzy/mcp
repo: Sequenzy/mcp
official: false
source: https://github.com/Sequenzy/mcp
tags: [mcp, email-calendar]
---

# Sequenzy/mcp

> [!info] Small context
> Sequenzy email marketing automation: manage subscribers, lists, segments, templates, campaigns, sequences, transactional emails and analytics.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [Sequenzy/mcp](https://github.com/Sequenzy/mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Sequenzy email marketing automation: manage subscribers, lists, segments, templates, campaigns, sequences, transactional emails and analytics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sequenzy - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
