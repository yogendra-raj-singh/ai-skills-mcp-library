---
type: mcp
category: Productivity & Office
name: wyattjoh/calendar-mcp
repo: wyattjoh/calendar-mcp
official: false
source: https://github.com/wyattjoh/calendar-mcp
tags: [mcp, productivity-office]
---

# wyattjoh/calendar-mcp

> [!info] Small context
> Access macOS Calendar events.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [wyattjoh/calendar-mcp](https://github.com/wyattjoh/calendar-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Access macOS Calendar events.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "wyattjoh - calendar-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
