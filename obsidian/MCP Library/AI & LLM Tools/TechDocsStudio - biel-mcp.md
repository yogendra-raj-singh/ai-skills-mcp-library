---
type: mcp
category: AI & LLM Tools
name: TechDocsStudio/biel-mcp
repo: TechDocsStudio/biel-mcp
official: false
source: https://github.com/TechDocsStudio/biel-mcp
tags: [mcp, ai-llm-tools]
---

# TechDocsStudio/biel-mcp

> [!info] Small context
> Answer questions from your product documentation using Biel.ai's RAG system.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [TechDocsStudio/biel-mcp](https://github.com/TechDocsStudio/biel-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Answer questions from your product documentation using Biel.ai's RAG system.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "techdocsstudio - biel-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
