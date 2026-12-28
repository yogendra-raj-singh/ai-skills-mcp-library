---
type: mcp
category: Education & Reference
name: lizhuojunx86/chinese-history-mcp
repo: lizhuojunx86/chinese-history-mcp
official: false
source: https://github.com/lizhuojunx86/chinese-history-mcp
tags: [mcp, education-reference]
---

# lizhuojunx86/chinese-history-mcp

> [!info] Small context
> Query classical Chinese texts from pre-Qin to Wei-Jin (Shiji, Zuozhuan, Analects and more) by event, person, place or virtue, with cited passages.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [lizhuojunx86/chinese-history-mcp](https://github.com/lizhuojunx86/chinese-history-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Query classical Chinese texts from pre-Qin to Wei-Jin (Shiji, Zuozhuan, Analects and more) by event, person, place or virtue, with cited passages.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lizhuojunx86 - chinese-history-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
