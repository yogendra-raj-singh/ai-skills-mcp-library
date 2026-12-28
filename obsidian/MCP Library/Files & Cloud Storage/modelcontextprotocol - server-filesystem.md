---
type: mcp
category: Files & Cloud Storage
name: modelcontextprotocol/server-filesystem
repo: modelcontextprotocol/servers
official: false
source: https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
tags: [mcp, files-cloud-storage]
---

# modelcontextprotocol/server-filesystem

> [!info] Small context
> Direct local file system access.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [modelcontextprotocol/server-filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Direct local file system access.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "modelcontextprotocol - server-filesystem": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
