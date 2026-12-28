---
type: mcp
category: Productivity & Office
name: proompteng/bilig
repo: proompteng/bilig
official: false
source: https://github.com/proompteng/bilig
tags: [mcp, productivity-office]
---

# proompteng/bilig

> [!info] Small context
> Headless WorkPaper server for spreadsheet formulas, workbook edits, JSON persistence and verified readback.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [proompteng/bilig](https://github.com/proompteng/bilig)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Headless WorkPaper server for spreadsheet formulas, workbook edits, JSON persistence and verified readback.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "proompteng - bilig": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
