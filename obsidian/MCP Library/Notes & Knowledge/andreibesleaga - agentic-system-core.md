---
type: mcp
category: Notes & Knowledge
name: andreibesleaga/agentic-system-core
repo: andreibesleaga/agentic-system-core
official: false
source: https://github.com/andreibesleaga/agentic-system-core
tags: [mcp, notes-knowledge]
---

# andreibesleaga/agentic-system-core

> [!info] Small context
> Serves a folder of Markdown notes over stdio: search, read, follow links and cite. Proposals come back as text; it writes nothing.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [andreibesleaga/agentic-system-core](https://github.com/andreibesleaga/agentic-system-core)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Serves a folder of Markdown notes over stdio: search, read, follow links and cite. Proposals come back as text; it writes nothing.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "andreibesleaga - agentic-system-core": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
