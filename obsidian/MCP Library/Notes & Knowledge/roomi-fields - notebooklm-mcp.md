---
type: mcp
category: Notes & Knowledge
name: roomi-fields/notebooklm-mcp
repo: roomi-fields/notebooklm-mcp
official: false
source: https://github.com/roomi-fields/notebooklm-mcp
tags: [mcp, notes-knowledge]
---

# roomi-fields/notebooklm-mcp

> [!info] Small context
> Automate Google NotebookLM: Q&A with citations, audio podcasts, video, content generation, source management and notebook library.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [roomi-fields/notebooklm-mcp](https://github.com/roomi-fields/notebooklm-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Automate Google NotebookLM: Q&A with citations, audio podcasts, video, content generation, source management and notebook library.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "roomi-fields - notebooklm-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
