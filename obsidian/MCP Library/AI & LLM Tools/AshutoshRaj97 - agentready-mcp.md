---
type: mcp
category: AI & LLM Tools
name: AshutoshRaj97/agentready-mcp
repo: AshutoshRaj97/agentready-mcp
official: false
source: https://github.com/AshutoshRaj97/agentready-mcp
tags: [mcp, ai-llm-tools]
---

# AshutoshRaj97/agentready-mcp

> [!info] Small context
> Index any website and ask questions about it, with cited answers grounded in its content via RAG.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [AshutoshRaj97/agentready-mcp](https://github.com/AshutoshRaj97/agentready-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Index any website and ask questions about it, with cited answers grounded in its content via RAG.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ashutoshraj97 - agentready-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
