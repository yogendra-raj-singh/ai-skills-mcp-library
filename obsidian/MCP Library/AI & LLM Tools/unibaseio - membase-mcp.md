---
type: mcp
category: AI & LLM Tools
name: unibaseio/membase-mcp
repo: unibaseio/membase-mcp
official: false
source: https://github.com/unibaseio/membase-mcp
tags: [mcp, ai-llm-tools]
---

# unibaseio/membase-mcp

> [!info] Small context
> Save and query agent memory in a distributed way with Membase.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [unibaseio/membase-mcp](https://github.com/unibaseio/membase-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Save and query agent memory in a distributed way with Membase.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "unibaseio - membase-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
