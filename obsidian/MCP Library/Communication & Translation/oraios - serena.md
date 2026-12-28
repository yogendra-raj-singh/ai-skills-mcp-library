---
type: mcp
category: Communication & Translation
name: oraios/serena
repo: oraios/serena
official: false
source: https://github.com/oraios/serena
tags: [mcp, communication-translation]
---

# oraios/serena

> [!info] Small context
> Coding agent that uses language servers for symbolic code operations.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [oraios/serena](https://github.com/oraios/serena)
- **Official / reference server:** —
- **Listed under:** Coding Agents

## What it does
Coding agent that uses language servers for symbolic code operations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "oraios - serena": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
