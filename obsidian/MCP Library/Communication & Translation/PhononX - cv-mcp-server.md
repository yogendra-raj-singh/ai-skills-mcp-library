---
type: mcp
category: Communication & Translation
name: PhononX/cv-mcp-server
repo: PhononX/cv-mcp-server
official: true
source: https://github.com/PhononX/cv-mcp-server
tags: [mcp, communication-translation]
---

# PhononX/cv-mcp-server

> [!info] Small context
> Create and manage Carbon Voice voice messages, conversations, direct messages, folders, voice memos and AI actions.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [PhononX/cv-mcp-server](https://github.com/PhononX/cv-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Create and manage Carbon Voice voice messages, conversations, direct messages, folders, voice memos and AI actions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "phononx - cv-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
