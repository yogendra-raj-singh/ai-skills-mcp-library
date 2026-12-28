---
type: mcp
category: AI & LLM Tools
name: thyn-ai/telys-sdk
repo: thyn-ai/telys-sdk
official: true
source: https://github.com/thyn-ai/telys-sdk
tags: [mcp, ai-llm-tools]
---

# thyn-ai/telys-sdk

> [!info] Small context
> Official Telys MCP server — private, on-device memory & retrieval for AI assistants: 19 tools covering memory CRUD, semantic + on-device BM25 lexical search, single-key filtered queries, compaction/IVF/tuning maintenance, and a self-refreshing repo auto-indexer. Stdio; introspection needs no credentials; execution requires the one-time free `telys login` (device authorization). `pipx install telys`

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [thyn-ai/telys-sdk](https://github.com/thyn-ai/telys-sdk)
- **Official / reference server:** ✅ yes
- **Listed under:** Knowledge & Memory

## What it does
Official Telys MCP server — private, on-device memory & retrieval for AI assistants: 19 tools covering memory CRUD, semantic + on-device BM25 lexical search, single-key filtered queries, compaction/IVF/tuning maintenance, and a self-refreshing repo auto-indexer. Stdio; introspection needs no credentials; execution requires the one-time free `telys login` (device authorization). `pipx install telys`

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thyn-ai - telys-sdk": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
