---
type: mcp
category: Productivity & Office
name: poolside-ventures/meetbot-mcp
repo: poolside-ventures/meetbot-mcp
official: true
source: https://github.com/poolside-ventures/meetbot-mcp
tags: [mcp, productivity-office]
---

# poolside-ventures/meetbot-mcp

> [!info] Small context
> Meet.bot scheduling: check calendar availability and book meetings on connected Google and Microsoft calendars.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [poolside-ventures/meetbot-mcp](https://github.com/poolside-ventures/meetbot-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Meet.bot scheduling: check calendar availability and book meetings on connected Google and Microsoft calendars.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "poolside-ventures - meetbot-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
