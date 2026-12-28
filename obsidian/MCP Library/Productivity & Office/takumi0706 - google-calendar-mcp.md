---
type: mcp
category: Productivity & Office
name: takumi0706/google-calendar-mcp
repo: takumi0706/google-calendar-mcp
official: false
source: https://github.com/takumi0706/google-calendar-mcp
tags: [mcp, productivity-office]
---

# takumi0706/google-calendar-mcp

> [!info] Small context
> Interface with the Google Calendar API.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [takumi0706/google-calendar-mcp](https://github.com/takumi0706/google-calendar-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Interface with the Google Calendar API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "takumi0706 - google-calendar-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
