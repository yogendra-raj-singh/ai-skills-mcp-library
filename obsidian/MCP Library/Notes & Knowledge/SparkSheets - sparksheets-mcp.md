---
type: mcp
category: Notes & Knowledge
name: SparkSheets/sparksheets-mcp
repo: saikiyusuke/sparksheets-mcp
official: false
source: https://github.com/saikiyusuke/sparksheets-mcp
tags: [mcp, notes-knowledge]
---

# SparkSheets/sparksheets-mcp

> [!info] Small context
> Collaborative spreadsheet for session management, knowledge base, task tracking and sheet operations.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [SparkSheets/sparksheets-mcp](https://github.com/saikiyusuke/sparksheets-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Collaborative spreadsheet for session management, knowledge base, task tracking and sheet operations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sparksheets - sparksheets-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
