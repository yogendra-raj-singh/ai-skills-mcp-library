---
type: mcp
category: Productivity & Office
name: rhylthyme/rhylthyme-mcp
repo: rhylthyme/rhylthyme-mcp
official: true
source: https://github.com/rhylthyme/rhylthyme-mcp
tags: [mcp, productivity-office]
---

# rhylthyme/rhylthyme-mcp

> [!info] Small context
> Plan multi-track schedules a person follows against a clock (recipes, lab protocols, event run-of-shows, workouts): validate programs, find the critical path and resource conflicts, import recipes and protocols, and publish a live shareable timeline.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [rhylthyme/rhylthyme-mcp](https://github.com/rhylthyme/rhylthyme-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Plan multi-track schedules a person follows against a clock (recipes, lab protocols, event run-of-shows, workouts): validate programs, find the critical path and resource conflicts, import recipes and protocols, and publish a live shareable timeline.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rhylthyme - rhylthyme-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
