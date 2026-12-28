---
type: mcp
category: AI & LLM Tools
name: heossihq/bee-public
repo: heossihq/bee-public
official: true
source: https://github.com/heossihq/bee-public
tags: [mcp, ai-llm-tools]
---

# heossihq/bee-public

> [!info] Small context
> Official Bee specialist-LLM gateway: install bee-sdk and run bee-mcp for chat, code, research, document and memory search, provenance verification and Quantum Reasoning Lab tools; model access follows the API key plan.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [heossihq/bee-public](https://github.com/heossihq/bee-public)
- **Official / reference server:** ✅ yes
- **Listed under:** Conversational AI

## What it does
Official Bee specialist-LLM gateway: install bee-sdk and run bee-mcp for chat, code, research, document and memory search, provenance verification and Quantum Reasoning Lab tools; model access follows the API key plan.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "heossihq - bee-public": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
