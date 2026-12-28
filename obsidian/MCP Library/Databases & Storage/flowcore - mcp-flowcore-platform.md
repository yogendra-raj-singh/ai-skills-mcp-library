---
type: mcp
category: Databases & Storage
name: flowcore/mcp-flowcore-platform
repo: flowcore-io/mcp-flowcore-platform
official: true
source: https://github.com/flowcore-io/mcp-flowcore-platform
tags: [mcp, databases-storage]
---

# flowcore/mcp-flowcore-platform

> [!info] Small context
> Interact with Flowcore to perform actions, ingest data, and analyze and cross-reference data in your own or public data cores.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [flowcore/mcp-flowcore-platform](https://github.com/flowcore-io/mcp-flowcore-platform)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Platforms

## What it does
Interact with Flowcore to perform actions, ingest data, and analyze and cross-reference data in your own or public data cores.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "flowcore - mcp-flowcore-platform": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
