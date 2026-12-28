---
type: mcp
category: Developer Tools & Git
name: jsdelivr/globalping-mcp-server
repo: jsdelivr/globalping-mcp-server
official: true
source: https://github.com/jsdelivr/globalping-mcp-server
tags: [mcp, developer-tools-git]
---

# jsdelivr/globalping-mcp-server

> [!info] Small context
> Run ping, traceroute, mtr, HTTP and DNS measurements from locations around the world via Globalping.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [jsdelivr/globalping-mcp-server](https://github.com/jsdelivr/globalping-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Run ping, traceroute, mtr, HTTP and DNS measurements from locations around the world via Globalping.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jsdelivr - globalping-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
