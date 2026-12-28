---
type: mcp
category: AI & LLM Tools
name: epicsagas/alcove
repo: epicsagas/alcove
official: false
source: https://github.com/epicsagas/alcove
tags: [mcp, ai-llm-tools]
---

# epicsagas/alcove

> [!info] Small context
> On-demand BM25 search over private project docs for coding agents, keeping docs out of public repos.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [epicsagas/alcove](https://github.com/epicsagas/alcove)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
On-demand BM25 search over private project docs for coding agents, keeping docs out of public repos.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "epicsagas - alcove": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
