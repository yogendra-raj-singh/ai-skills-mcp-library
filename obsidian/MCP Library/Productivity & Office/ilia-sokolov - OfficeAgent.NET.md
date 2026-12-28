---
type: mcp
category: Productivity & Office
name: ilia-sokolov/OfficeAgent.NET
repo: ilia-sokolov/OfficeAgent.NET
official: true
source: https://github.com/ilia-sokolov/OfficeAgent.NET
tags: [mcp, productivity-office]
---

# ilia-sokolov/OfficeAgent.NET

> [!info] Small context
> Edit Word (.docx) files on disk or SharePoint: tracked changes, tables, styles, comments and content controls, validated and previewed before saving.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [ilia-sokolov/OfficeAgent.NET](https://github.com/ilia-sokolov/OfficeAgent.NET)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Edit Word (.docx) files on disk or SharePoint: tracked changes, tables, styles, comments and content controls, validated and previewed before saving.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ilia-sokolov - officeagent.net": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
