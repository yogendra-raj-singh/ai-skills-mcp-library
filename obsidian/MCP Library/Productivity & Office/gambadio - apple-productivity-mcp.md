---
type: mcp
category: Productivity & Office
name: gambadio/apple-productivity-mcp
repo: gambadio/apple-productivity-mcp
official: false
source: https://github.com/gambadio/apple-productivity-mcp
tags: [mcp, productivity-office]
---

# gambadio/apple-productivity-mcp

> [!info] Small context
> 133 tools for local Apple apps, iWork documents, files and media, plus optional allowlisted Shortcuts.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [gambadio/apple-productivity-mcp](https://github.com/gambadio/apple-productivity-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
133 tools for local Apple apps, iWork documents, files and media, plus optional allowlisted Shortcuts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gambadio - apple-productivity-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
