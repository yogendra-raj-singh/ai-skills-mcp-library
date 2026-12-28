---
type: mcp
category: Productivity & Office
name: slidecraft-in/presentations-ai-mcp-server
repo: slidecraft-in/presentations-ai-mcp-server
official: true
source: https://github.com/slidecraft-in/presentations-ai-mcp-server
tags: [mcp, productivity-office]
---

# slidecraft-in/presentations-ai-mcp-server

> [!info] Small context
> Generate and edit presentations from a topic, text or document (PDF, DOCX, PPTX) and export to PPTX, PDF, images or a shareable link.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [slidecraft-in/presentations-ai-mcp-server](https://github.com/slidecraft-in/presentations-ai-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Generate and edit presentations from a topic, text or document (PDF, DOCX, PPTX) and export to PPTX, PDF, images or a shareable link.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "slidecraft-in - presentations-ai-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
