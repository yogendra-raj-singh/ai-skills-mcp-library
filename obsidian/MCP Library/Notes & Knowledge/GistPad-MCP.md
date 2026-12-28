---
type: mcp
category: Notes & Knowledge
name: GistPad-MCP
repo: lostintangent/gistpad-mcp
official: false
source: https://github.com/lostintangent/gistpad-mcp
tags: [mcp, notes-knowledge]
---

# GistPad-MCP

> [!info] Small context
> Manage personal knowledge, daily notes and reusable prompts in GitHub Gists, as a companion to GistPad.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [GistPad-MCP](https://github.com/lostintangent/gistpad-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Manage personal knowledge, daily notes and reusable prompts in GitHub Gists, as a companion to GistPad.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gistpad-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
