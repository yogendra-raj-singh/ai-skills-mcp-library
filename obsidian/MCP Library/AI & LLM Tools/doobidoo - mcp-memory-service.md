---
type: mcp
category: AI & LLM Tools
name: doobidoo/mcp-memory-service
repo: doobidoo/mcp-memory-service
official: false
source: https://github.com/doobidoo/mcp-memory-service
tags: [mcp, ai-llm-tools]
---

# doobidoo/mcp-memory-service

> [!info] Small context
> Memory service with semantic search, persistent storage and autonomous memory consolidation.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Memory service with semantic search, persistent storage and autonomous memory consolidation.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "doobidoo - mcp-memory-service": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
