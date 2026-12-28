---
type: mcp
category: Notes & Knowledge
name: krtw00/konbu
repo: krtw00/konbu
official: false
source: https://github.com/krtw00/konbu
tags: [mcp, notes-knowledge]
---

# krtw00/konbu

> [!info] Small context
> Self-hostable all-in-one planner: calendar, notes, todos and bookmarks.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [krtw00/konbu](https://github.com/krtw00/konbu)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Self-hostable all-in-one planner: calendar, notes, todos and bookmarks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "krtw00 - konbu": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
