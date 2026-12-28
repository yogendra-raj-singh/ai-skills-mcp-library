---
type: mcp
category: Files & Cloud Storage
name: BlazingCDN/BlazingCDN-MCP
repo: BlazingCDN/BlazingCDN-MCP
official: true
source: https://github.com/BlazingCDN/BlazingCDN-MCP
tags: [mcp, files-cloud-storage]
---

# BlazingCDN/BlazingCDN-MCP

> [!info] Small context
> Manage BlazingCDN zones, cache purge and warm-up, traffic metrics, custom domains, cloud storage and Video CDN; read-only by default.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [BlazingCDN/BlazingCDN-MCP](https://github.com/BlazingCDN/BlazingCDN-MCP)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Manage BlazingCDN zones, cache purge and warm-up, traffic metrics, custom domains, cloud storage and Video CDN; read-only by default.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "blazingcdn - blazingcdn-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
