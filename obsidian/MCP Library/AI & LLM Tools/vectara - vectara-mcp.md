---
type: mcp
category: AI & LLM Tools
name: vectara/vectara-mcp
repo: vectara/vectara-mcp
official: false
source: https://github.com/vectara/vectara-mcp
tags: [mcp, ai-llm-tools]
---

# vectara/vectara-mcp

> [!info] Small context
> Access Vectara's RAG-as-a-service platform.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [vectara/vectara-mcp](https://github.com/vectara/vectara-mcp)
- **Official / reference server:** —
- **Listed under:** end to end RAG platforms

## What it does
Access Vectara's RAG-as-a-service platform.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vectara - vectara-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
