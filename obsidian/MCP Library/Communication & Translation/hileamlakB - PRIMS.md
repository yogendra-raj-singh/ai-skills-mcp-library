---
type: mcp
category: Communication & Translation
name: hileamlakB/PRIMS
repo: hileamlakB/PRIMS
official: false
source: https://github.com/hileamlakB/PRIMS
tags: [mcp, communication-translation]
---

# hileamlakB/PRIMS

> [!info] Small context
> Python runtime interpreter that executes submitted code in an isolated environment.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [hileamlakB/PRIMS](https://github.com/hileamlakB/PRIMS)
- **Official / reference server:** —
- **Listed under:** Code Execution

## What it does
Python runtime interpreter that executes submitted code in an isolated environment.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hileamlakb - prims": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
