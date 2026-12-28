---
type: mcp
category: Files & Cloud Storage
name: backmeupplz/tugport
repo: backmeupplz/tugport
official: true
source: https://github.com/backmeupplz/tugport
tags: [mcp, files-cloud-storage]
---

# backmeupplz/tugport

> [!info] Small context
> Self-hosted deploy platform in one Rust binary with a built-in MCP endpoint: agents with scoped API keys deploy, roll back, read logs and manage env, domains, databases and backups.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [backmeupplz/tugport](https://github.com/backmeupplz/tugport)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Self-hosted deploy platform in one Rust binary with a built-in MCP endpoint: agents with scoped API keys deploy, roll back, read logs and manage env, domains, databases and backups.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "backmeupplz - tugport": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
