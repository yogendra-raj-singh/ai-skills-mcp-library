---
type: mcp
category: Productivity & Office
name: A1-x-Tech/mcp-google-docs
repo: A1-x-Tech/mcp-google-docs
official: false
source: https://github.com/A1-x-Tech/mcp-google-docs
tags: [mcp, productivity-office]
---

# A1-x-Tech/mcp-google-docs

> [!info] Small context
> Google Docs API: read documents as text, structure or Markdown, and edit ranges, styles, tables and comments.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [A1-x-Tech/mcp-google-docs](https://github.com/A1-x-Tech/mcp-google-docs)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Google Docs API: read documents as text, structure or Markdown, and edit ranges, styles, tables and comments.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "a1-x-tech - mcp-google-docs": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
