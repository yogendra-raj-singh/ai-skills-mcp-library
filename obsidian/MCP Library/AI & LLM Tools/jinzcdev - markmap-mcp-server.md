---
type: mcp
category: AI & LLM Tools
name: jinzcdev/markmap-mcp-server
repo: jinzcdev/markmap-mcp-server
official: false
source: https://github.com/jinzcdev/markmap-mcp-server
tags: [mcp, ai-llm-tools]
---

# jinzcdev/markmap-mcp-server

> [!info] Small context
> Convert Markdown into interactive markmap mind maps with PNG/JPG/SVG export and live browser preview.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [jinzcdev/markmap-mcp-server](https://github.com/jinzcdev/markmap-mcp-server)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Convert Markdown into interactive markmap mind maps with PNG/JPG/SVG export and live browser preview.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jinzcdev - markmap-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
