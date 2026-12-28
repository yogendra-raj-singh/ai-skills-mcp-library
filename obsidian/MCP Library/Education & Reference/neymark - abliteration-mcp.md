---
type: mcp
category: Education & Reference
name: neymark/abliteration-mcp
repo: neymark/abliteration-mcp
official: true
source: https://github.com/neymark/abliteration-mcp
tags: [mcp, education-reference]
---

# neymark/abliteration-mcp

> [!info] Small context
> 18 read-only tools over the abliteration.org catalog: every abliterated and uncensored LLM on Hugging Face, their method classification, download trends, deletion history, and four alignment indices.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [neymark/abliteration-mcp](https://github.com/neymark/abliteration-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Research

## What it does
18 read-only tools over the abliteration.org catalog: every abliterated and uncensored LLM on Hugging Face, their method classification, download trends, deletion history, and four alignment indices.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "neymark - abliteration-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
