---
type: mcp
category: Notes & Knowledge
name: dengls24/annota
repo: dengls24/annota
official: false
source: https://github.com/dengls24/annota
tags: [mcp, notes-knowledge]
---

# dengls24/annota

> [!info] Small context
> Annotate papers in Zotero: highlight key findings with semantic color coding, explain formulas and write structured reading notes.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [dengls24/annota](https://github.com/dengls24/annota)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Annotate papers in Zotero: highlight key findings with semantic color coding, explain formulas and write structured reading notes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dengls24 - annota": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
