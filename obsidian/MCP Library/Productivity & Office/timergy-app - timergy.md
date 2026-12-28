---
type: mcp
category: Productivity & Office
name: timergy-app/timergy
repo: timergy-app/timergy
official: false
source: https://github.com/timergy-app/timergy
tags: [mcp, productivity-office]
---

# timergy-app/timergy

> [!info] Small context
> Doodle-style scheduling polls: create polls, vote, get results and finalize.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [timergy-app/timergy](https://github.com/timergy-app/timergy)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Doodle-style scheduling polls: create polls, vote, get results and finalize.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "timergy-app - timergy": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
