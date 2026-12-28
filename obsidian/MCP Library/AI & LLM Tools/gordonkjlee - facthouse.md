---
type: mcp
category: AI & LLM Tools
name: gordonkjlee/facthouse
repo: gordonkjlee/facthouse
official: false
source: https://github.com/gordonkjlee/facthouse
tags: [mcp, ai-llm-tools]
---

# gordonkjlee/facthouse

> [!info] Small context
> Local memory engine for AI tools, stored in a SQLite file you own.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [gordonkjlee/facthouse](https://github.com/gordonkjlee/facthouse)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Local memory engine for AI tools, stored in a SQLite file you own.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gordonkjlee - facthouse": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
