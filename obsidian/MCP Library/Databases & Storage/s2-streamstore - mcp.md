---
type: mcp
category: Databases & Storage
name: s2-streamstore/mcp
repo: s2-streamstore/mcp
official: true
source: https://github.com/s2-streamstore/mcp
tags: [mcp, databases-storage]
---

# s2-streamstore/mcp

> [!info] Small context
> Interact with the S2 serverless stream platform.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [s2-streamstore/mcp](https://github.com/s2-streamstore/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Interact with the S2 serverless stream platform.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "s2-streamstore - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
