---
type: mcp
category: Productivity & Office
name: B-C-Software/doconda-mcp
repo: B-C-Software/doconda-mcp
official: true
source: https://github.com/B-C-Software/doconda-mcp
tags: [mcp, productivity-office]
---

# B-C-Software/doconda-mcp

> [!info] Small context
> Create, review and edit editable Word, PowerPoint, Excel and PDF files from any AI agent via the Doconda API; local (npx) or remote.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [B-C-Software/doconda-mcp](https://github.com/B-C-Software/doconda-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Create, review and edit editable Word, PowerPoint, Excel and PDF files from any AI agent via the Doconda API; local (npx) or remote.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "b-c-software - doconda-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
