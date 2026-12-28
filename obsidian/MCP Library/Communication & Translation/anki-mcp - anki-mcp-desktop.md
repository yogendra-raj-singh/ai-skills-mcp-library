---
type: mcp
category: Communication & Translation
name: anki-mcp/anki-mcp-desktop
repo: anki-mcp/anki-mcp-desktop
official: false
source: https://github.com/anki-mcp/anki-mcp-desktop
tags: [mcp, communication-translation]
---

# anki-mcp/anki-mcp-desktop

> [!info] Small context
> Anki integration for managing notes and decks through natural language.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [anki-mcp/anki-mcp-desktop](https://github.com/anki-mcp/anki-mcp-desktop)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Anki integration for managing notes and decks through natural language.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "anki-mcp - anki-mcp-desktop": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
