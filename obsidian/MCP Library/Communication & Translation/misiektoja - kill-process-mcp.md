---
type: mcp
category: Communication & Translation
name: misiektoja/kill-process-mcp
repo: misiektoja/kill-process-mcp
official: false
source: https://github.com/misiektoja/kill-process-mcp
tags: [mcp, communication-translation]
---

# misiektoja/kill-process-mcp

> [!info] Small context
> List and terminate OS processes via natural language queries.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [misiektoja/kill-process-mcp](https://github.com/misiektoja/kill-process-mcp)
- **Official / reference server:** —
- **Listed under:** Coding Agents

## What it does
List and terminate OS processes via natural language queries.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "misiektoja - kill-process-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
