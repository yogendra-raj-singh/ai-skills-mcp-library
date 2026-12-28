---
type: mcp
category: AI & LLM Tools
name: kaliaboi/mcp-zotero
repo: kaliaboi/mcp-zotero
official: false
source: https://github.com/kaliaboi/mcp-zotero
tags: [mcp, ai-llm-tools]
---

# kaliaboi/mcp-zotero

> [!info] Small context
> Work with collections and sources in your Zotero Cloud library.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [kaliaboi/mcp-zotero](https://github.com/kaliaboi/mcp-zotero)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Work with collections and sources in your Zotero Cloud library.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kaliaboi - mcp-zotero": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
