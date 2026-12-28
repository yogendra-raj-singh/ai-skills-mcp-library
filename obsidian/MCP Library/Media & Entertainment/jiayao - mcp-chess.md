---
type: mcp
category: Media & Entertainment
name: jiayao/mcp-chess
repo: jiayao/mcp-chess
official: false
source: https://github.com/jiayao/mcp-chess
tags: [mcp, media-entertainment]
---

# jiayao/mcp-chess

> [!info] Small context
> Chess opponent that plays against LLMs.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [jiayao/mcp-chess](https://github.com/jiayao/mcp-chess)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Chess opponent that plays against LLMs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jiayao - mcp-chess": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
