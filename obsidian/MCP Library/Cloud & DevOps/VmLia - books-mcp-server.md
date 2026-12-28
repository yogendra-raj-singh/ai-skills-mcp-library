---
type: mcp
category: Cloud & DevOps
name: VmLia/books-mcp-server
repo: VmLia/books-mcp-server
official: false
source: https://github.com/VmLia/books-mcp-server
tags: [mcp, cloud-devops]
---

# VmLia/books-mcp-server

> [!info] Small context
> Query book information.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [VmLia/books-mcp-server](https://github.com/VmLia/books-mcp-server)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Query book information.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vmlia - books-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
