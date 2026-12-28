---
type: mcp
category: Developer Tools & Git
name: infino-ai/code-context
repo: infino-ai/code-context
official: true
source: https://github.com/infino-ai/code-context
tags: [mcp, developer-tools-git]
---

# infino-ai/code-context

> [!info] Small context
> Local code search for coding agents: hybrid keyword and semantic search with SQL relevance ranking over a plain-file index.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [infino-ai/code-context](https://github.com/infino-ai/code-context)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Local code search for coding agents: hybrid keyword and semantic search with SQL relevance ranking over a plain-file index.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "infino-ai - code-context": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
