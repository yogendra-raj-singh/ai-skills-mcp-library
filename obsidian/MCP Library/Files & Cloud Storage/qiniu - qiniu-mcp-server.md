---
type: mcp
category: Files & Cloud Storage
name: qiniu/qiniu-mcp-server
repo: qiniu/qiniu-mcp-server
official: false
source: https://github.com/qiniu/qiniu-mcp-server
tags: [mcp, files-cloud-storage]
---

# qiniu/qiniu-mcp-server

> [!info] Small context
> Access Qiniu Cloud products such as Cloud Storage and media processing services.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [qiniu/qiniu-mcp-server](https://github.com/qiniu/qiniu-mcp-server)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Access Qiniu Cloud products such as Cloud Storage and media processing services.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "qiniu - qiniu-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
