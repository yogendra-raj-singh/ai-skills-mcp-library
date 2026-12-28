---
type: mcp
category: AI & LLM Tools
name: jaimenbell/rag-mcp
repo: jaimenbell/rag-mcp
official: false
source: https://github.com/jaimenbell/rag-mcp
tags: [mcp, ai-llm-tools]
---

# jaimenbell/rag-mcp

> [!info] Small context
> Minimal local RAG that vector-searches a document corpus and returns cited passages.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [jaimenbell/rag-mcp](https://github.com/jaimenbell/rag-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Minimal local RAG that vector-searches a document corpus and returns cited passages.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jaimenbell - rag-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
