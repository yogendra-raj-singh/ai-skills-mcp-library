---
type: mcp
category: Files & Cloud Storage
name: hmk/box-mcp-server
repo: hmk/box-mcp-server
official: false
source: https://github.com/hmk/box-mcp-server
tags: [mcp, files-cloud-storage]
---

# hmk/box-mcp-server

> [!info] Small context
> Box integration for listing, reading and searching files.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [hmk/box-mcp-server](https://github.com/hmk/box-mcp-server)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Box integration for listing, reading and searching files.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hmk - box-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
