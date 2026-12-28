---
type: mcp
category: Productivity & Office
name: getalai/alai-mcp-server
repo: getalai/alai-mcp-server
official: true
source: https://github.com/getalai/alai-mcp-server
tags: [mcp, productivity-office]
---

# getalai/alai-mcp-server

> [!info] Small context
> Generate, edit and export AI presentations to PDF, PPTX or a shareable link.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [getalai/alai-mcp-server](https://github.com/getalai/alai-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Generate, edit and export AI presentations to PDF, PPTX or a shareable link.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "getalai - alai-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
