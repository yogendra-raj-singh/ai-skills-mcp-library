---
type: mcp
category: Files & Cloud Storage
name: mark3labs/mcp-filesystem-server
repo: mark3labs/mcp-filesystem-server
official: false
source: https://github.com/mark3labs/mcp-filesystem-server
tags: [mcp, files-cloud-storage]
---

# mark3labs/mcp-filesystem-server

> [!info] Small context
> Local file system access.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [mark3labs/mcp-filesystem-server](https://github.com/mark3labs/mcp-filesystem-server)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Local file system access.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mark3labs - mcp-filesystem-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
