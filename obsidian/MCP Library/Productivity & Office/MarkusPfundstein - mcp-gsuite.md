---
type: mcp
category: Productivity & Office
name: MarkusPfundstein/mcp-gsuite
repo: MarkusPfundstein/mcp-gsuite
official: false
source: https://github.com/MarkusPfundstein/mcp-gsuite
tags: [mcp, productivity-office]
---

# MarkusPfundstein/mcp-gsuite

> [!info] Small context
> Integration with Gmail and Google Calendar.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [MarkusPfundstein/mcp-gsuite](https://github.com/MarkusPfundstein/mcp-gsuite)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Integration with Gmail and Google Calendar.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "markuspfundstein - mcp-gsuite": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
