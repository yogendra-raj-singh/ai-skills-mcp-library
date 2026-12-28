---
type: mcp
category: Notes & Knowledge
name: gamosoft/NoteDiscovery
repo: gamosoft/NoteDiscovery
official: false
source: https://github.com/gamosoft/NoteDiscovery
tags: [mcp, notes-knowledge]
---

# gamosoft/NoteDiscovery

> [!info] Small context
> Self-hosted Markdown knowledge base with a web UI: search, read, create, edit, tag and template notes.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [gamosoft/NoteDiscovery](https://github.com/gamosoft/NoteDiscovery)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Self-hosted Markdown knowledge base with a web UI: search, read, create, edit, tag and template notes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gamosoft - notediscovery": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
