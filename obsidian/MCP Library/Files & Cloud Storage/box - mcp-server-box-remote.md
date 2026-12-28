---
type: mcp
category: Files & Cloud Storage
name: box/mcp-server-box-remote
repo: box/mcp-server-box-remote
official: true
source: https://github.com/box/mcp-server-box-remote/
tags: [mcp, files-cloud-storage]
---

# box/mcp-server-box-remote

> [!info] Small context
> Access Box content: search, ask questions about files and folders, and extract data.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [box/mcp-server-box-remote](https://github.com/box/mcp-server-box-remote/)
- **Official / reference server:** ✅ yes
- **Listed under:** File Systems

## What it does
Access Box content: search, ask questions about files and folders, and extract data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "box - mcp-server-box-remote": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
