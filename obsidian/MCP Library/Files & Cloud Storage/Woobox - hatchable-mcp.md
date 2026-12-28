---
type: mcp
category: Files & Cloud Storage
name: Woobox/hatchable-mcp
repo: Woobox/hatchable-mcp
official: true
source: https://github.com/Woobox/hatchable-mcp
tags: [mcp, files-cloud-storage]
---

# Woobox/hatchable-mcp

> [!info] Small context
> Build and host full-stack web apps and sites on Hatchable, with per-project database, auth, storage, domains and cron.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [Woobox/hatchable-mcp](https://github.com/Woobox/hatchable-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Build and host full-stack web apps and sites on Hatchable, with per-project database, auth, storage, domains and cron.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "woobox - hatchable-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
