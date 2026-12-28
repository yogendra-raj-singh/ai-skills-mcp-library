---
type: mcp
category: AI & LLM Tools
name: 0xshellming/mcp-summarizer
repo: 0xshellming/mcp-summarizer
official: false
source: https://github.com/0xshellming/mcp-summarizer
tags: [mcp, ai-llm-tools]
---

# 0xshellming/mcp-summarizer

> [!info] Small context
> Summarize plain text, web pages, PDF documents, EPUB books and HTML content.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [0xshellming/mcp-summarizer](https://github.com/0xshellming/mcp-summarizer)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Summarize plain text, web pages, PDF documents, EPUB books and HTML content.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "0xshellming - mcp-summarizer": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
