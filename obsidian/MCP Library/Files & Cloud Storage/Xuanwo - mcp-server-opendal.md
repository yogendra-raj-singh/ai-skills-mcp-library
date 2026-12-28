---
type: mcp
category: Files & Cloud Storage
name: Xuanwo/mcp-server-opendal
repo: Xuanwo/mcp-server-opendal
official: false
source: https://github.com/Xuanwo/mcp-server-opendal
tags: [mcp, files-cloud-storage]
---

# Xuanwo/mcp-server-opendal

> [!info] Small context
> Access any storage backend through Apache OpenDAL.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [Xuanwo/mcp-server-opendal](https://github.com/Xuanwo/mcp-server-opendal)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Access any storage backend through Apache OpenDAL.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "xuanwo - mcp-server-opendal": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
