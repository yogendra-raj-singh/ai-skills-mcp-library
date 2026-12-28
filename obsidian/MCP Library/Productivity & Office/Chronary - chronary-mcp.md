---
type: mcp
category: Productivity & Office
name: Chronary/chronary-mcp
repo: Chronary/chronary-mcp
official: true
source: https://github.com/Chronary/chronary-mcp
tags: [mcp, productivity-office]
---

# Chronary/chronary-mcp

> [!info] Small context
> Chronary calendar API for AI agents: events, availability, meeting-time search, scheduling proposals, availability rules, webhooks and iCal feeds.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [Chronary/chronary-mcp](https://github.com/Chronary/chronary-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Chronary calendar API for AI agents: events, availability, meeting-time search, scheduling proposals, availability rules, webhooks and iCal feeds.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "chronary - chronary-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
