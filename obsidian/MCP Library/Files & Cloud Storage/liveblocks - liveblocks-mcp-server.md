---
type: mcp
category: Files & Cloud Storage
name: liveblocks/liveblocks-mcp-server
repo: liveblocks/liveblocks-mcp-server
official: true
source: https://github.com/liveblocks/liveblocks-mcp-server
tags: [mcp, files-cloud-storage]
---

# liveblocks/liveblocks-mcp-server

> [!info] Small context
> Create, modify and delete Liveblocks rooms, threads, comments, notifications and more, with read access to Storage and Yjs.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [liveblocks/liveblocks-mcp-server](https://github.com/liveblocks/liveblocks-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Create, modify and delete Liveblocks rooms, threads, comments, notifications and more, with read access to Storage and Yjs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "liveblocks - liveblocks-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
