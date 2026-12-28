---
type: mcp
category: Productivity & Office
name: manavmishra/ZeroSlop
repo: manavmishra/ZeroSlop
official: false
source: https://github.com/manavmishra/ZeroSlop
tags: [mcp, productivity-office]
---

# manavmishra/ZeroSlop

> [!info] Small context
> Score and edit AI-assisted prose, with checks for changes to names, numbers, quotations and links.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [manavmishra/ZeroSlop](https://github.com/manavmishra/ZeroSlop)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Score and edit AI-assisted prose, with checks for changes to names, numbers, quotations and links.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "manavmishra - zeroslop": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
