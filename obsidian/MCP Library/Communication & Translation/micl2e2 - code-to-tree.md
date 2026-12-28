---
type: mcp
category: Communication & Translation
name: micl2e2/code-to-tree
repo: micl2e2/code-to-tree
official: false
source: https://github.com/micl2e2/code-to-tree
tags: [mcp, communication-translation]
---

# micl2e2/code-to-tree

> [!info] Small context
> Convert source code into an AST, regardless of language.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [micl2e2/code-to-tree](https://github.com/micl2e2/code-to-tree)
- **Official / reference server:** —
- **Listed under:** Coding Agents

## What it does
Convert source code into an AST, regardless of language.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "micl2e2 - code-to-tree": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
