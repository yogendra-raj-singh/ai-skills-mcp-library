---
type: mcp
category: Developer Tools & Git
name: docker/hub-mcp
repo: docker/hub-mcp
official: true
source: https://github.com/docker/hub-mcp
tags: [mcp, developer-tools-git]
---

# docker/hub-mcp

> [!info] Small context
> Interact with Docker Hub: repositories, search and Docker Hardened Images.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [docker/hub-mcp](https://github.com/docker/hub-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Interact with Docker Hub: repositories, search and Docker Hardened Images.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "docker - hub-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
