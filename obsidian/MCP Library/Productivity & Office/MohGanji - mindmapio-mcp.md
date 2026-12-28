---
type: mcp
category: Productivity & Office
name: MohGanji/mindmapio-mcp
repo: MohGanji/mindmapio-mcp
official: true
source: https://github.com/MohGanji/mindmapio-mcp
tags: [mcp, productivity-office]
---

# MohGanji/mindmapio-mcp

> [!info] Small context
> Create mindmaps of any topic in [mindmap.io](https://mindmap.io/) from Claude, Cursor or any AI agent. Every node can be an AI chat. Also hosted at https://mindmap.io/mcp with OAuth.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [MohGanji/mindmapio-mcp](https://github.com/MohGanji/mindmapio-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Create mindmaps of any topic in [mindmap.io](https://mindmap.io/) from Claude, Cursor or any AI agent. Every node can be an AI chat. Also hosted at https://mindmap.io/mcp with OAuth.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mohganji - mindmapio-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
