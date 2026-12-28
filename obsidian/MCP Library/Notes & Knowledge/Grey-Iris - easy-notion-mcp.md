---
type: mcp
category: Notes & Knowledge
name: Grey-Iris/easy-notion-mcp
repo: Grey-Iris/easy-notion-mcp
official: false
source: https://github.com/Grey-Iris/easy-notion-mcp
tags: [mcp, notes-knowledge]
---

# Grey-Iris/easy-notion-mcp

> [!info] Small context
> Markdown-first Notion access: converts markdown to Notion blocks and back, with documented round-trip support.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [Grey-Iris/easy-notion-mcp](https://github.com/Grey-Iris/easy-notion-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Markdown-first Notion access: converts markdown to Notion blocks and back, with documented round-trip support.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "grey-iris - easy-notion-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
