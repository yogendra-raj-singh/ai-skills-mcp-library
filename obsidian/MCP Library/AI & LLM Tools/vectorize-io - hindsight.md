---
type: mcp
category: AI & LLM Tools
name: vectorize-io/hindsight
repo: vectorize-io/hindsight
official: false
source: https://github.com/vectorize-io/hindsight
tags: [mcp, ai-llm-tools]
---

# vectorize-io/hindsight

> [!info] Small context
> Hindsight: long-term memory for AI agents modeled on human memory.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Hindsight: long-term memory for AI agents modeled on human memory.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vectorize-io - hindsight": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
