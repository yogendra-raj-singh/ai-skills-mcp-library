---
type: mcp
category: Notes & Knowledge
name: evc-team-relay-mcp
repo: entire-vc/evc-team-relay-mcp
official: false
source: https://github.com/entire-vc/evc-team-relay-mcp
tags: [mcp, notes-knowledge]
---

# evc-team-relay-mcp

> [!info] Small context
> Read and write notes in your Obsidian vault.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [evc-team-relay-mcp](https://github.com/entire-vc/evc-team-relay-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Read and write notes in your Obsidian vault.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "evc-team-relay-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
