---
type: mcp
category: Files & Cloud Storage
name: LincolnBurrows2017/filesystem-mcp
repo: LincolnBurrows2017/filesystem-mcp
official: false
source: https://github.com/LincolnBurrows2017/filesystem-mcp
tags: [mcp, files-cloud-storage]
---

# LincolnBurrows2017/filesystem-mcp

> [!info] Small context
> File system operations: read, write, search, copy and move, with path restrictions.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [LincolnBurrows2017/filesystem-mcp](https://github.com/LincolnBurrows2017/filesystem-mcp)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
File system operations: read, write, search, copy and move, with path restrictions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lincolnburrows2017 - filesystem-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
