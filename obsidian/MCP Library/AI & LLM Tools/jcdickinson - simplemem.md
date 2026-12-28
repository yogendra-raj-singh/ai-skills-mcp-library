---
type: mcp
category: AI & LLM Tools
name: jcdickinson/simplemem
repo: jcdickinson/simplemem
official: false
source: https://github.com/jcdickinson/simplemem
tags: [mcp, ai-llm-tools]
---

# jcdickinson/simplemem

> [!info] Small context
> Simple memory for coding agents using DuckDB and VoyageAI.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [jcdickinson/simplemem](https://github.com/jcdickinson/simplemem)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Simple memory for coding agents using DuckDB and VoyageAI.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jcdickinson - simplemem": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
