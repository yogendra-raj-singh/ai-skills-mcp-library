---
type: mcp
category: Files & Cloud Storage
name: 8b-is/smart-tree
repo: 8b-is/smart-tree
official: false
source: https://github.com/8b-is/smart-tree
tags: [mcp, files-cloud-storage]
---

# 8b-is/smart-tree

> [!info] Small context
> Directory visualization with semantic analysis, compressed AI-oriented output formats and file categorization.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [8b-is/smart-tree](https://github.com/8b-is/smart-tree)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Directory visualization with semantic analysis, compressed AI-oriented output formats and file categorization.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "8b-is - smart-tree": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
