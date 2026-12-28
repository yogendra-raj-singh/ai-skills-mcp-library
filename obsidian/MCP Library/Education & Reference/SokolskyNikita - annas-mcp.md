---
type: mcp
category: Education & Reference
name: SokolskyNikita/annas-mcp
repo: SokolskyNikita/annas-mcp
official: false
source: https://github.com/SokolskyNikita/annas-mcp
tags: [mcp, education-reference]
---

# SokolskyNikita/annas-mcp

> [!info] Small context
> Search Anna's Archive for books and journal articles by title, author, topic or DOI, and download the chosen file.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [SokolskyNikita/annas-mcp](https://github.com/SokolskyNikita/annas-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Search Anna's Archive for books and journal articles by title, author, topic or DOI, and download the chosen file.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sokolskynikita - annas-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
