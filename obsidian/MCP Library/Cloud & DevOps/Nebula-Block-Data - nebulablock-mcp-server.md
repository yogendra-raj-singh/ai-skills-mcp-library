---
type: mcp
category: Cloud & DevOps
name: Nebula-Block-Data/nebulablock-mcp-server
repo: Nebula-Block-Data/nebulablock-mcp-server
official: false
source: https://github.com/Nebula-Block-Data/nebulablock-mcp-server
tags: [mcp, cloud-devops]
---

# Nebula-Block-Data/nebulablock-mcp-server

> [!info] Small context
> Access the full NebulaBlock API.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [Nebula-Block-Data/nebulablock-mcp-server](https://github.com/Nebula-Block-Data/nebulablock-mcp-server)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Access the full NebulaBlock API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nebula-block-data - nebulablock-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
