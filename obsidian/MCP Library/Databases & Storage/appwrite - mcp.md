---
type: mcp
category: Databases & Storage
name: appwrite/mcp
repo: appwrite/mcp
official: true
source: https://github.com/appwrite/mcp
tags: [mcp, databases-storage]
---

# appwrite/mcp

> [!info] Small context
> Manage Appwrite databases, auth, users, functions, storage, messaging and more.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [appwrite/mcp](https://github.com/appwrite/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Manage Appwrite databases, auth, users, functions, storage, messaging and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "appwrite - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
