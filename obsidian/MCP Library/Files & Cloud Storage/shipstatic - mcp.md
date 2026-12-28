---
type: mcp
category: Files & Cloud Storage
name: shipstatic/mcp
repo: shipstatic/mcp
official: false
source: https://github.com/shipstatic/mcp
tags: [mcp, files-cloud-storage]
---

# shipstatic/mcp

> [!info] Small context
> Deploy and manage static sites: upload files, get a URL and connect custom domains.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [shipstatic/mcp](https://github.com/shipstatic/mcp)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Deploy and manage static sites: upload files, get a URL and connect custom domains.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "shipstatic - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
