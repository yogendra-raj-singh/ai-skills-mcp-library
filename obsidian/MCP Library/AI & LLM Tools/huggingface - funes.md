---
type: mcp
category: AI & LLM Tools
name: huggingface/funes
repo: huggingface/funes
official: true
source: https://github.com/huggingface/funes
tags: [mcp, ai-llm-tools]
---

# huggingface/funes

> [!info] Small context
> Read-only recall over your past Claude Code, Codex, pi and Hermes sessions: semantic search for past decisions, rationale and findings, plus tools to list sessions, get the gist of one, find exact strings in it and read its turns. Works on your local memory or on any memory published as a Hugging Face dataset.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [huggingface/funes](https://github.com/huggingface/funes)
- **Official / reference server:** ✅ yes
- **Listed under:** Knowledge & Memory

## What it does
Read-only recall over your past Claude Code, Codex, pi and Hermes sessions: semantic search for past decisions, rationale and findings, plus tools to list sessions, get the gist of one, find exact strings in it and read its turns. Works on your local memory or on any memory published as a Hugging Face dataset.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "huggingface - funes": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
