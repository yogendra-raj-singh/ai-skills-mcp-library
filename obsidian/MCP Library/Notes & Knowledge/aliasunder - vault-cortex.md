---
type: mcp
category: Notes & Knowledge
name: aliasunder/vault-cortex
repo: aliasunder/vault-cortex
official: false
source: https://github.com/aliasunder/vault-cortex
tags: [mcp, notes-knowledge]
---

# aliasunder/vault-cortex

> [!info] Small context
> Standalone Obsidian vault server: hybrid search, notes and files, memory and tasks; run locally or self-host for remote access.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [aliasunder/vault-cortex](https://github.com/aliasunder/vault-cortex)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Standalone Obsidian vault server: hybrid search, notes and files, memory and tasks; run locally or self-host for remote access.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "aliasunder - vault-cortex": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
